# Validação, desempenho e confiabilidade

Metas propostas para orientar as mudanças, não resultados medidos. Confirmar máquina de referência, budgets e tolerâncias na primeira prova; não reduzir metas para esconder regressão sem ADR/revisão. Não usar ambiente de produção/evento como laboratório.

## Instrumentação e baseline

Registrar commit/build (release para benchmark), Windows, driver, GPU/VRAM, CPU/RAM, armazenamento, adapter LUID, monitores e refresh, energia, codec/profile/bit depth/chroma, resolução, FPS/VFR, duração, bitrate, composição, slices, camadas, preview, transições e SDKs. Repetir mesmos arquivos/cenários pelo menos 3 vezes quando comparar. Aquecimento 30 s separado de janela de medição; coletar dados locais sem perturbar render. Usar clocks monotônicos, PresentMon/ETW/GPUView ou equivalente e contador interno. Não inferir hardware decode apenas de CPU baixa: registrar elemento/backend, caps, device, Video Decode e evidência de memory type. Medir cópias GPU→CPU, GPU→GPU, upload CPU→GPU separadamente.

Comparar com Resolume no mesmo hardware e arquivo (H.264 direto; DXV apenas baseline adicional, não requisito para uso). Mesmo mapping/saída/carga visual; documentar diferenças e medir drops/cadência e não só FPS médio. Não prometer superioridade até dados. Distinguir frame de fonte (30 fps repetido em 60 Hz é normal) de frame de saída perdido; contabilizar VFR e refresh mismatch.

## Metas iniciais para qualificação

| Cenário | Objetivo proposto |
|---|---|
| Render sólido + mapping a 60 Hz | p99 trabalho de CPU/render-submit e GPU dentro do orçamento de 16,67 ms medido por etapa, sem assumir soma indevida; cadência de apresentação regular; p95/p99 frametime e misses documentados |
| H.264 1080p30/60, 4K30 + fundo simples | reprodução contínua 30 min em GPU qualificada; alvo zero drops inesperados em condições estáveis, limite piloto ≤0,1% frames de fonte perdidos e sem sequências >2, investigar todos; medir missed presents separadamente |
| 4K60 / múltiplas saídas | benchmark de capacidade; não declarar suporte universal. Publicar configuração realmente aprovada |
| Arquivo pronto → primeiro quadro ao vivo | alvo p95 ≤150 ms após disparo para clip em estado Ready; importação até Ready alvo p95 ≤2 s em MP4 local representativo, condicionado a tamanho/estrutura/SSD; medir cold e warm |
| A/V | alvo erro absoluto ≤50 ms em fixture com beep/flash, sem drift acumulado >50 ms em 30 min; medir ponta a ponta inclusive output e dispositivo de áudio quando possível |
| VRAM | limite configurável com reserva; filas bounded, sem crescimento não limitado, sem paging por preload em cenário aprovado; medir budgets e pico |
| UI/importação | drag/resize/thumbnail/scan não congela program; teste sob carga e importação simultânea; sem abrir desktop/diálogo na saída |
| Entrada inteligente | com delays de exemplo 500 ms preto/150 ms retorno, transição em até delay + 2 frames de saída após detector válido, medir latência de origem separadamente; nunca oscilar próximo ao limiar, sem queda de imagem estática |
| Soak | piloto 4 h em laboratório; release candidato 12 h com alternância de mídia, inputs, hotplug/recovery; nenhum crash/hang, nenhuma exposição de desktop e sem crescimento monotônico de recursos após warm-up; registrar limites |

## Fixtures e testes focados

Gerar arquivos sintéticos de licença clara (barras, números, timestamp, gradiente, flash/beep, alpha, letterbox, cena quase preta, tela estática, variações de frame rate e sample rate). Manter scripts/manifestos e hashes dos arquivos gerados, não armazenar grandes binários ou vídeos de clientes. Fixtures extras: MP4 truncated/corrupt, missing media, nome Unicode, path longo, arquivo removido enquanto ativo, VFR, rotation metadata, áudio ausente, aspect ratio fora do padrão, resolução acima da capacidade, formato não suportado. Testes de orientação e SDR color range, primaries, gamma, composição alpha e scaling. Usar vídeo 1080p e 4K conforme hardware.

- Unitários: retângulos/UV/anchors/crop/packing, schema/migração, state machine e histerese, PTS/clock, bounded queue, políticas de transição, ações de segurança. Simular clock e perda de fonte com fixtures.
- Integração GPU: textura conhecida + readback apenas em teste, comparar golden de pixel com tolerância definida, monitor selecionado, duas saídas com refresh diferente, resize, occlusion, desconexão/reconexão, device removed injetado quando viável.
- Decode/áudio: formatos qualificados, backend usado, fallback CPU forçado, invalid inputs, seek básico/restart/EOS, pause/resume, sync de áudio e troca do device. Não exigir reverse/scrub.
- Automação: preto full/limited range, ruído, ROI, letterbox, cena escura válida, freeze estático, perda de conexão, frame velho/último mantido por SDK, reconnect, jitter e override. Verificar que outras layers e clips não mudaram. Luma key não equivale a black detection.
- Entradas: Spout sender local, NDI sender autorizado em rede de teste, capture card real, enumeração/perda/reconexão, formato/FPS, áudio/mute e sincronização. Simuladores não qualificam equipamento.
- UX: testar operação com operadores reais, tarefa cronometrada, erro e recuperação. Computer use/GUI automation quando disponível para fluxos de UI, guardar screenshots/ações; não confundir com validação física de LED.
- Projeto: save/reopen, autosave, crash/restart, paths relocados, compatibilidade schema, monitor ausente, preset. Não retomar áudio/program sozinho.

## Quality gates

Durante cada tarefa, rodar somente testes afetados e checks pertinentes; antes de Archive, todos os aceites da mudança, regressões diretas, checks locais obrigatórios. Antes do piloto/release, suíte ampla, instalação limpa, matriz de hardware e soak. Sem marcar aprovado se hardware ausente; registrar bloqueio e ação exata. Se release não atende meta, limitar configuração suportada ou corrigir; não usar em evento crítico sem autorização.

Evidência mínima por mudança em seu tasks.md/registro: data, SHA, ambiente, comando/ação e resultado, métricas com unidade e amostra, logs/capturas locais sanitizados, falhas, próximos passos. Guardar relatórios resumidos versionados em docs/benchmarks/ quando existirem. Sem logs com credenciais ou nomes/caminhos de clientes em repo público.
