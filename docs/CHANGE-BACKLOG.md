# Catálogo de mudanças OpenSpec

Backlog de propostas futuras, **não specs implementadas nem mudanças aprovadas**. IDs são estáveis; criar em openspec/changes/<change-id>/ somente quando chegar a vez, a partir do código e specs consolidados. Cada Propose deve materializar proposal, deltas testáveis, design quando necessário e tasks; não copiar o texto sem revisão. Se item for grande, desdobrar antes de Apply e ajustar roadmap. Testes, segurança, licença e UX conforme AGENTS.md e VALIDATION.md são transversais.

## 01 — bootstrap-render-output

**Marco:** M0 · **Dependências:** - · **Estado:** proposta ativa, não aprovada

**Objetivo:** Fundação e saída D3D11.

**Escopo:** Rust mínimo, build/checks, seleção de monitor, test pattern e blackout.

**Aceite inicial:** 10 min 60 Hz medido em GPU física, seleção e unplug seguros, build limpo; ADR-001.

**Fora de escopo:** Vídeo/áudio/mapping/UI final.

## 02 — prove-hardware-video-decode

**Marco:** M0 · **Dependências:** 01 · **Estado:** backlog

**Objetivo:** Decode H.264 GPU.

**Escopo:** Spike GStreamer D3D11/DXVA via Rust, MP4/H.264 8-bit 4:2:0, texture interop e render SDR; fallback controlado. Comparar Media Foundation/FFmpeg se interop falhar.

**Aceite inicial:** Registrar backend, caps D3D11Memory, LUID, cópias e 1080p30/60 + 4K30; sem readback integral na rota GPU, teste CPU fallback; ADR-002.

**Fora de escopo:** Interface final, codecs extras, áudio.

## 03 — add-linear-playback-buffer

**Marco:** M0 · **Dependências:** 02 · **Estado:** backlog

**Objetivo:** Playback linear e cache.

**Escopo:** Demux/PTS, filas bounded, play/pause/restart, EOS e preload de mídia com orçamento VRAM; diagnóstico e cancelamento.

**Aceite inicial:** 30 min, VFR, arquivo inválido, buffer limitado, nenhum bloqueio na saída sob importação; comparar H.264 com Resolume.

**Fora de escopo:** Reverse, scrub preciso, áudio.

## 04 — add-synchronized-audio

**Marco:** M1 · **Dependências:** 03 · **Estado:** backlog

**Objetivo:** Áudio e relógio A/V.

**Escopo:** Decode áudio, device output, volume/mute, sync PTS, play/pause/EOS e reancoragem; clock mestre; fallback sem áudio.

**Aceite inicial:** Beep/flash, meta ≤50 ms e drift ≤50 ms em 30 min, falha/troca de device; ADR-003.

**Fora de escopo:** Normalização LUFS, audio de entradas.

## 05 — add-rectangular-mapping

**Marco:** M1 · **Dependências:** 04 · **Estado:** backlog

**Objetivo:** Mapping retangular e saídas.

**Escopo:** Modelo input/output, slices crop/scale/rot/flip, sampling 1:1, monitor adicional, identificação e test cards; API/core + controle de teste mínimo.

**Aceite inicial:** Testar 3 slices, pixels e coords exatos, duas saídas/refresh, unplug sem desviar saída; golden e hardware.

**Fora de escopo:** Editor visual completo, warp/edge blending.

## 06 — define-operator-workspace

**Marco:** M1 · **Dependências:** 05 · **Estado:** backlog

**Objetivo:** Workspace e UI nativa.

**Escopo:** Protótipo HTML navegável e revisão; avaliar egui e alternativa nativa, preview/program separados e shell dockável.

**Aceite inicial:** Aprovação do protótipo; prova de preview sem readback integral e sem afetar output; ADR-004, DPI/resize/teclado.

**Fora de escopo:** Grid e mídia completos, reimplementação do motor.

## 07 — add-clip-layer-grid

**Marco:** M1 · **Dependências:** 06 · **Estado:** backlog

**Objetivo:** Clips, layers, decks.

**Escopo:** Modelo de composição, IDs, layers/opacity, slots, coluna/deck, trigger/stop, normal blend, preview/arm, erro de fonte; vídeo já existente.

**Aceite inicial:** Disparar 2 layers, coluna e stop sem alterar outras, preview privado; teste de estado e UI.

**Fora de escopo:** Efeitos, automação entrada, transições complexas.

## 08 — add-media-browser-images

**Marco:** M1 · **Dependências:** 07 · **Estado:** backlog

**Objetivo:** Browser e imagens.

**Escopo:** Drag/drop MP4/PNG/JPEG, thumbnail assíncrona, busca/recentes, arquivo ausente, alpha e metadata, múltiplos arquivos em slots.

**Aceite inicial:** Importar sem conversão durante program; PNG alpha correto, arquivo inválido e Unicode, UI responsiva.

**Fora de escopo:** Catálogo cloud/SQLite obrigatório.

## 09 — add-clip-positioning

**Marco:** M1 · **Dependências:** 08 · **Estado:** backlog

**Objetivo:** Posicionamento visual.

**Escopo:** Fit/Fill/Stretch/Original, 9 anchors, handles, crop/giro/snap, campos em pixels, reset e undo/redo da edição.

**Aceite inicial:** Testar 1:1, aspect ratio, crop e alinhamento em tamanhos diferentes; mapping preservado.

**Fora de escopo:** Warp de output.

## 10 — add-mapping-workspace

**Marco:** M2 · **Dependências:** 09,05 · **Estado:** backlog

**Objetivo:** Editor de mapping LED.

**Escopo:** Editor visual source/dest, rotas comp/layer/grupo, módulos LED, packing sugerido, snap, espelhar, multi-select, test cards e aplicar seguro.

**Aceite inicial:** 6×4 de 192 gera 1152×768; painel central/laterais recebem fontes corretas; overlay e clipping avisados; aprovação por operador.

**Fora de escopo:** Warp/máscara/edge blend, controle de processadora.

## 11 — add-project-persistence

**Marco:** M2 · **Dependências:** 10 · **Estado:** backlog

**Objetivo:** Projetos e presets.

**Escopo:** Formato .stage proposto, schema versionado, save atomic, presets de mapping, autosave, re-link e monitor ausente.

**Aceite inicial:** Round trip, arquivo corrompido, crash/write interruption e recuperação; program não habilita sozinho.

**Fora de escopo:** Cloud, colaboração.

## 12 — add-live-transitions

**Marco:** M2 · **Dependências:** 11 · **Estado:** backlog

**Objetivo:** Transições e fim de vídeo.

**Escopo:** Cut/fade/crossfade, loop/once/hold/retorno ao fundo, progresso/tempo restante e política áudio/blackout/freeze.

**Aceite inicial:** Trocas e EOS sem flash preto indevido, transição limitada em VRAM, áudio conforme política.

**Fora de escopo:** BPM, efeitos avançados.

## 13 — add-procedural-backgrounds

**Marco:** M2 · **Dependências:** 12 · **Estado:** backlog

**Objetivo:** Fundos procedurais GPU.

**Escopo:** Cor/gradiente/ondas/partículas/geometria, parâmetros, seed, paleta e presets temáticos; shaders versionados e orçamento.

**Aceite inicial:** Mesma seed e configuração reprodutíveis, resolução arbitrária, 60 Hz em perfil de teste; ajuste sem compilar shader ao vivo.

**Fora de escopo:** Shader arbitrário/nodal, IA.

## 14 — add-spout-input

**Marco:** M3 · **Dependências:** 13 · **Estado:** backlog

**Objetivo:** Entrada Spout.

**Escopo:** Descoberta/select sender, share texture interop, adapter, status, disconnect/reconnect e preview.

**Aceite inicial:** Sender real, mesma GPU, reconexão, falha/adapter diferente avisados, sem travar program; notices.

**Fora de escopo:** Spout output, automação.

## 15 — add-capture-input

**Marco:** M3 · **Dependências:** 14 · **Estado:** backlog

**Objetivo:** Placas de captura.

**Escopo:** Enumeração Media Foundation, formatos e seleção, timestamps, bounded queue, loss/reconnect, áudio opcional mute default.

**Aceite inicial:** Placa real, troca de formato, desconexão e reconexão; distinguir perda de sinal de ausência de movimento.

**Fora de escopo:** SDKs específicos não validados.

## 16 — add-ndi-input

**Marco:** M3 · **Dependências:** 15 · **Estado:** backlog

**Objetivo:** Entrada NDI opcional.

**Escopo:** Adaptador opcional, discovery e seleção, status/conexões, jitter, upload se necessário, runtime ausente, áudio opcional; revisão SDK.

**Aceite inicial:** Sender real/rede de teste, perda com último frame retido, reconnect; core funciona sem runtime; termos revisados.

**Fora de escopo:** NDI output, bundling sem autorização.

## 17 — add-smart-input-fallback

**Marco:** M3 · **Dependências:** 16 · **Estado:** backlog

**Objetivo:** Entrada inteligente.

**Escopo:** Armar input, GPU luminance reduction, proporção/ROI, perda de sinal, debounce/histerese, fade, override e política áudio follow-video.

**Aceite inicial:** Spout/capture/NDI: preto, quase preto, cena escura, slide estático, sinal perdido/retido, reconnect; layer abaixo aparece, outras intactas.

**Fora de escopo:** IA, trocar cues/decks automaticamente.

## 18 — add-luma-key

**Marco:** M3 · **Dependências:** 17 · **Estado:** backlog

**Objetivo:** Remoção de fundo preto.

**Escopo:** Shader luma key com threshold, softness, invert opcional, alpha e preview, separado do detector de quadro inteiro.

**Aceite inicial:** Fixture pixels preto/cinza/cores + alpha; transição suave, não alterar status de sinal ou outras layers.

**Fora de escopo:** Chroma key complexo, segmentação IA.

## 19 — harden-live-operation

**Marco:** M4 · **Dependências:** 18 · **Estado:** backlog

**Objetivo:** Piloto e robustez.

**Escopo:** Proteção de output, recuperação de GPU/device, shutdown, gerenciamento de recursos, erros, diagnósticos, teste de instalação limpa e piloto controlado.

**Aceite inicial:** Soak 4h; matriz GPU/inputs; recuperação, blackout/freeze; aprovação operador, nenhum crash/hang ou desktop exposto.

**Fora de escopo:** Release público antes de licença/validação.

## 20 — add-ceremony-tools

**Marco:** M5 · **Dependências:** 19 · **Estado:** backlog

**Objetivo:** Ferramentas de cerimonial.

**Escopo:** Cue list opcional, texto/QR/cronômetro com layer e presets; dividir em mudanças separadas na Explore se necessário.

**Aceite inicial:** Jornada real e conteúdo legível; cue list não interfere no grid; QR decodificável e relógio correto.

**Fora de escopo:** Editor de vídeo, automação externa complexa.

## 21 — add-projection-warp

**Marco:** M5 · **Dependências:** 19 · **Estado:** backlog

**Objetivo:** Warp e máscaras.

**Escopo:** Warp quatro pontos e máscara poligonal, com editor e precisão; dividir em duas mudanças se escopo crescer.

**Aceite inicial:** Pontos de referência e máscara validados em projetor, undo/redo; sem alterar slices LED existentes.

**Fora de escopo:** Edge blend.

## 22 — add-edge-blending

**Marco:** M5 · **Dependências:** 21 · **Estado:** backlog

**Objetivo:** Edge blending.

**Escopo:** Overlap e rampas de blend/gamma calibráveis, teste em projetores.

**Aceite inicial:** Dois projetores reais, sobreposição e rampas calibradas, sem alterar rotas LED.

**Fora de escopo:** Calibração automática por câmera.

## 23 — import-resolume-mapping

**Marco:** M5 · **Dependências:** 19 · **Estado:** backlog

**Objetivo:** Importação de mapping.

**Escopo:** Importar XML autorizado, detectar versão, preview do resultado, relatório de campos não suportados.

**Aceite inicial:** Fixtures de versões conhecidas, erro sem modificar projeto, conferir pixels e rotas após importação.

**Fora de escopo:** Importar composições/efeitos/codecs proprietários.

## 24 — add-extended-codecs

**Marco:** M5 · **Dependências:** 19 · **Estado:** backlog

**Objetivo:** Compatibilidade de mídia.

**Escopo:** H.265/HEVC, AV1, VP9/MOV e color pipeline adicional conforme hardware/licenças; selecionar um por mudança se necessário.

**Aceite inicial:** Matriz de formatos e fallback real; sem regressão H.264, não prometer HDR universal.

**Fora de escopo:** Codec próprio ou conversão obrigatória.

## 25 — add-spout-output

**Marco:** M5 · **Dependências:** 19 · **Estado:** backlog

**Objetivo:** Spout output.

**Escopo:** Publicar composição ou output como sender local opcional, compartilhamento de textura e isolamento.

**Aceite inicial:** Receiver real, reconnect, métricas de cópias e ausência de loops; output físico preservado.

**Fora de escopo:** NDI output.

## 26 — add-remote-controls

**Marco:** M5 · **Dependências:** 19 · **Estado:** backlog

**Objetivo:** MIDI e OSC.

**Escopo:** Mapeamento de comandos locais, MIDI/OSC opt-in; dividir por protocolo se necessário, controle de acesso/rede.

**Aceite inicial:** Trigger/blackout testados com hardware/cliente real, porta/rede configuráveis; sem ativar por padrão.

**Fora de escopo:** Timecode/DMX.

## 27 — qualify-public-release

**Marco:** M6 · **Dependências:** 19 + mudanças M5 selecionadas · **Estado:** backlog

**Objetivo:** Release candidato.

**Escopo:** Licença aprovada, dependências/SBOM, instalador Windows, docs operador, soak 12h e teste limpo; release só com aprovação.

**Aceite inicial:** Matriz publicada, ausência de falhas críticas, licenças e instalador conferidos; rollback documentado.

**Fora de escopo:** Publicação automática ou suporte não validado.

## Critério para criar a próxima mudança

Concluir e arquivar a anterior, ler specs consolidadas, confirmar dependências, selecionar apenas um item, checar ambiente/SDK/UX e reescrever cenários verificáveis e tarefas pequenas. Parar para aprovação. Não criar dezenas de diretórios ativos e não iniciar código com base neste catálogo sozinho.
