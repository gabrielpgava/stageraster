# Arquitetura — decisões e hipóteses

## 1. Direção

Rust stable; Windows x64 (Windows 11 como referência, Windows 10 apenas se validado) primeiro. Manter domínio e matemática portáveis para um futuro macOS/Linux, mas não implementar múltiplos backends no MVP. Evitar serviços, webview no caminho da saída, microserviços e abstrações sem benefício. Um processo com fronteiras claras; isolamento em processo auxiliar só se falhas reais justificarem.

### Candidatos a validar

| Área | Opção inicial | Alternativa / condição |
|---|---|---|
| GPU | Direct3D 11 + DXGI via windows-rs | wgpu se interop de vídeo e compartilhamento forem demonstrados; D3D12 não é pré-requisito |
| Mídia | GStreamer + gstreamer-rs e d3d11h264dec | Media Foundation ou FFmpeg hwaccel se interoperabilidade, distribuição ou estabilidade forem inadequadas |
| GPU decode | D3D11/DXVA no adaptador escolhido | NVDEC específico somente se benefício medido; software fallback explícito |
| Áudio | Pipeline GStreamer com clock/PTS e saída WASAPI quando disponível | Implementação específica se sincronização não atender |
| Interface | egui em janela nativa, backend compatível com D3D11 | Avaliar renderer egui D3D11 ou outra UI nativa após spike; não introduzir cópia GPU→CPU para preview |
| Janela/saída | Win32/winit conforme prova | DXGI swapchain por monitor e output independente |
| Shaders | HLSL compilado e versionado | WGSL apenas se backend exigir |
| Entrada | Spout2 SDK, captura Media Foundation, NDI SDK opcional | adaptadores isolados; DeckLink específico somente demanda e prova |
| Persistência | serde + JSON versionado, arquivo .stage proposto | SQLite só se catálogo justificar; sem servidor de banco obrigatório |
| Diagnóstico | tracing, contadores, ETW/GPUView/PresentMon quando disponíveis | ferramentas reais de laboratório, sem telemetria obrigatória |

Referências: https://gstreamer.freedesktop.org/documentation/d3d11/d3d11h264dec.html (saída possível NV12 em D3D11Memory); https://github.com/microsoft/windows-rs ; https://github.com/leadedge/Spout2 ; https://docs.ndi.video/all/developing-with-ndi/sdk/licensing ; https://github.com/emilk/egui . Documentação não garante zero-copy na nossa aplicação. A decisão final depende dos spikes 01–04, registrando ADR com drivers, versões e licença.

## 2. Pipeline

Arquivo → demux/parse → decode assíncrono → fila de frames com PTS → seleção do frame devido → conversão NV12/P010→RGB na GPU conforme metadados → composição → mapping/slices → swapchains.

Entradas externas e geradores entregam a mesma abstração de frame/fonte. Áudio segue fluxo próprio com timestamps e clock mestre comum. Preview usa a mesma lógica visual, mas estado isolado e resolução/orçamento reduzidos. Nunca bloquear o compositor para esperar mídia futura.

### Contrato de frames (conceitual)

VideoFrame: surface/handle opaco com ownership/refcount, dimensões, format, color metadata (range/matrix/transfer/primaries), PTS e duração quando conhecidos, generation/source ID, flags de validade e origem. FrameLease controla vida útil, sincronização e devolução da superfície ao pool. Não armazenar ponteiro COM sem ownership; encapsular unsafe em adaptadores pequenos, revisar Send/Sync, lifetime e thread affinity. CPU fallback carrega textura uma vez e informa modo/copied_bytes. Não pressupor que NDI/capture entreguem textura GPU; upload limitado quando necessário.

Usar o mesmo DXGI adapter LUID e, se possível, o mesmo device D3D11 ou recursos compartilháveis com sincronização documentada. Contexto imediato sob ownership claro; multithread protection/interop conforme SDK. Se decoder surface não puder ser amostrada, cópia GPU→GPU para pool próprio é aceitável e medida; não chamar Map/readback para cada quadro. Fila do decoder deve devolver superfícies rapidamente; não reter centenas de superfícies do decoder e causar starvation.

## 3. Buffers, relógio e render

- Clock monotônico; playback linear por PTS (não contar frames por FPS presumido), VFR, pause/resume e start com âncora temporal. Com áudio, preferir clock do pipeline/dispositivo; medir drift, repetir/drop vídeo vencido sem bloquear áudio; não acelerar áudio arbitrariamente. Sem áudio, clock monotônico. EOS explícito: hold/loop/retornar; regras no clip.
- Filas bounded por bytes e duração. Começar em 250–500 ms de frames prontos, testar buffer adaptativo até 1–3 s somente se VRAM e throughput permitirem. Em NV12 1080p30 ≈93 MB/s; 4K60 ≈746 MB/s, antes de padding e demais buffers. Não decodificar arquivo inteiro nem fixar 3 s para todas as GPUs. Comprimido em cache opcional e limitado, sem requisito de carregar todo arquivo.
- Usar orçamento DXGI de memória e reserva para compositor, preview, transições e sistema; backpressure, descartar quadros atrasados, reduzir preload antes de paging. Métricas por fonte: queued frames/time/bytes, decode backend, drops, underruns e cópias. Preload da próxima mídia sem bloquear saída e com cancelamento.
- Render loop recebe comandos limitados, aplica snapshot imutável/consistente em frame boundary, usa pools e texturas reutilizáveis. Nada de I/O bloqueante, locks longos, alocação massiva, logging síncrono ou espera de UI. Separar clock/render, mídia, UI e persistência. Uma saída lenta não pode travar as outras indefinidamente; validar scheduling DXGI, occlusion, refresh mismatch, monitor hotplug e device lost.
- Core controla graph de layers/clip ativo, opacidade, transformação, blend normal e transição. Mapping consome composição ou render target de layer/grupo, seleciona UV/região e transforma para retângulo/mesh de destino. Evitar duplicar decode por slice. Pixel-perfect sem filtro linear quando escala 1:1; documentar sampler para escala.
- Color: pipeline SDR Rec.709 como base proposta; RGB/sRGB e NV12 limited/full range, BT.601/709/2020 conforme metadados e fallback explícito; HDR→SDR somente com conversão definida e testada ou aviso. Alpha consistente (straight/premultiplied); evitar gamma incorreto em blend/fade. Testar barras, rampas, cromas, bordas e orientação.

## 4. Entradas inteligentes

Adaptador reporta Connected/NoSignal/Receiving/Error, last_frame_at e timestamps de captura quando disponíveis. Ausência de movimento nunca implica perda de sinal. Detector GPU reduz luminância (pequeno resultado agregado, readback assíncrono) e calcula proporção de pixels abaixo do limiar dentro de ROI opcional; tratar faixa limitada, letterbox, ruído e cenas escuras. Sem IA ou readback integral.

Automação por clip armado: Manual / Auto / Force visible / Force hidden. Estado separado de sinal (unknown, valid, lost) e conteúdo (unknown, image, black). Histerese, debounce distintos para entrada/saída, timeout dependente de origem, cut/fade monotônico. Inicialmente transparente até sinal válido; reset ao trocar origem. Um fade voluntário para preto pode ser interpretado como ausência; modo desabilitável. Mostrar motivo e meter; aplicar mudança de opacidade no compositor e não trocar cue/deck. Áudio de entrada tem política independente (mute default; quando follow-video ativo, fade/mute em fallback).

## 5. Modelo de projeto proposto

Project { schema_version, project_id, composition, decks, assets, mappings, settings }. Deck contém grid de slots por layer/coluna; IDs estáveis. Asset referencia URI/caminho local, não embute vídeo. Clip contém source, transform, playback, audio, automation. Layer mantém ordem, opacity/mute, grupo/roteamento. Output referencia monitor identificável, retângulos físicos, slices; identidade de monitor não depende apenas de índice. Slice source (composition/layer/group) + input_rect + destination_rect + optional warp/mask. Estados runtime (handles, timestamps, live cue) separados do documento. Persistir preset com atomic replace, cópia anterior e autosave separado; versão/migração e validação de limites. Não reativar program/som automaticamente após crash/reboot sem política segura e confirmação.

## 6. Organização prevista

Criar somente módulos necessários às entregas. Candidatos de evolução: app (UI/command shell), core (estado/IDs/transform/clock), graphics (GPU/compositor/output/mapping), media (decode/clock/audio), inputs (adaptadores por feature), generators, project (persistência), diagnostics. Começar pequeno, Cargo workspace apenas com crates úteis; não criar cascas vazias nem duplicar contratos. Manter interfaces dirigidas por casos reais, testes puros onde possível. SDKs opcionais por feature/load dinâmico com mensagem de indisponibilidade; núcleo sem NDI runtime. Evitar C++ próprio salvo bridge FFI pequena e necessária.

## 7. Falhas e segurança

Estado de saída seguro: não enviar desktop/preview; janela fullscreen sem decoração, monitor confirmado, blackout prioritário sobre todas as fontes. Freeze visual e áudio com política explícita (por padrão áudio silenciado em freeze/blackout de emergência, confirmar na UX). Perda de output: notificar, manter os demais, não mover para monitor primário automaticamente. Device removed: tentar recriar recursos de modo limitado, fallback/blackout, diagnóstico; não entrar em loop. Arquivo inválido: marcar erro, preservar conteúdo anterior. Shutdown com cancelamento e join controlados. Logs locais rotativos, sanitizar caminhos em diagnósticos exportados.

## 8. ADRs e portões

- ADR-001 (proposto, mudança 01): D3D11 + DXGI e gestão de outputs, alternativas e hardware observado.
- ADR-002 (proposto, mudança 02): pipeline de decode, device/texture interop e fallback; medir cópias.
- ADR-003 (proposto, mudança 04): clock e sincronização A/V.
- ADR-004 (proposto, mudança 06): toolkit desktop e preview nativo; prova de latência.
- ADR-005 (proposto, antes de contribuições/release): licença, SDKs e redistribuição.
Não criar ADRs como se decisões estivessem validadas. Guardar em docs/adr/ quando adotadas.
