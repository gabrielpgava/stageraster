# Roadmap — ordem de implementação

A execução é sequencial e orientada por entregas observáveis. Rust e operação institucional são decisões de produto; frameworks, metas de performance e hardware suportado ainda são hipóteses. Não usar cronograma por semanas como compromisso. O tamanho e a ordem abaixo são propostas; o mantenedor aprova cada mudança e pode reordenar somente após verificar dependências.

| Marco | Mudanças | Resultado / portão |
|---|---|---|
| M0 — Prova técnica | 01–03 | Saída real, H.264 GPU com evidência de interop e playback linear sem travamento observado. **Go/no-go**: se o caminho GPU não reduzir gargalos, investigar antes de UI. |
| M1 — Operação básica | 04–09 | Áudio sincronizado, mapping físico básico, workspace, clips/layers, browser e posicionamento. A UI nasce sobre motor já medido. |
| M2 — LED funcional | 10–13 | Mapping visual, projetos/presets, transições e fundos GPU. Testar em laboratório com painel central/laterais. |
| M3 — Inputs inteligentes | 14–18 | Spout/captura/NDI opcional, automação de sinal/preto e luma key. Hardware real e transições estáveis. |
| M4 — Piloto operacional | 19 | Proteções, recuperação e soak 4 h; validação de operador. Não substituir software de evento crítico antes de aceite e plano de fallback. |
| M5 — Evolução | 20–26 | Funcionalidades posteriores por prioridade de campo, individualmente; não bloquear piloto nem obrigar todos os itens para release. |
| M6 — Release | 27 | Licença, redistribuição, instalador, matriz e soak 12 h; autorização de publicação. Pode ocorrer após M4 sem M5 se escopo aprovado. |

## Ordem e dependências

| # | Change ID | Depende | Entrega |
|---|---|---|---|
| 01 | `bootstrap-render-output` | - | Fundação e saída D3D11 |
| 02 | `prove-hardware-video-decode` | 01 | Decode H.264 GPU |
| 03 | `add-linear-playback-buffer` | 02 | Playback linear e cache |
| 04 | `add-synchronized-audio` | 03 | Áudio e relógio A/V |
| 05 | `add-rectangular-mapping` | 04 | Mapping retangular e saídas |
| 06 | `define-operator-workspace` | 05 | Workspace e UI nativa |
| 07 | `add-clip-layer-grid` | 06 | Clips, layers, decks |
| 08 | `add-media-browser-images` | 07 | Browser e imagens |
| 09 | `add-clip-positioning` | 08 | Posicionamento visual |
| 10 | `add-mapping-workspace` | 09,05 | Editor de mapping LED |
| 11 | `add-project-persistence` | 10 | Projetos e presets |
| 12 | `add-live-transitions` | 11 | Transições e fim de vídeo |
| 13 | `add-procedural-backgrounds` | 12 | Fundos procedurais GPU |
| 14 | `add-spout-input` | 13 | Entrada Spout |
| 15 | `add-capture-input` | 14 | Placas de captura |
| 16 | `add-ndi-input` | 15 | Entrada NDI opcional |
| 17 | `add-smart-input-fallback` | 16 | Entrada inteligente |
| 18 | `add-luma-key` | 17 | Remoção de fundo preto |
| 19 | `harden-live-operation` | 18 | Piloto e robustez |
| 20 | `add-ceremony-tools` | 19 | Ferramentas de cerimonial |
| 21 | `add-projection-warp` | 19 | Warp e máscaras |
| 22 | `add-edge-blending` | 21 | Edge blending |
| 23 | `import-resolume-mapping` | 19 | Importação de mapping |
| 24 | `add-extended-codecs` | 19 | Compatibilidade de mídia |
| 25 | `add-spout-output` | 19 | Spout output |
| 26 | `add-remote-controls` | 19 | MIDI e OSC |
| 27 | `qualify-public-release` | 19 + mudanças M5 selecionadas | Release candidato |

Os números são ordem padrão, não prefixos obrigatórios do ID. As dependências são mínimas; aplicar sempre em ordem sequencial, uma mudança ativa. Em M5 a ordem pode mudar conforme prioridade sem violar dependências. Itens 20, 21, 24, 26 podem ser divididos na fase Explore em mudanças menores; não juntar funcionalidades independentes por conveniência. O catálogo [CHANGE-BACKLOG](CHANGE-BACKLOG.md) define o aceite inicial de cada uma.

## Estado de execução

- 01: proposta ativa, aguardando aprovação.
- 02–27: backlog, nenhuma mudança ativa ou código criado.
- Próxima ação: validar/revisar a proposta 01 no ambiente de desenvolvimento, decidir licença do projeto com mantenedor e identificar máquina Windows com GPU física. Aplicar 01 somente com autorização; arquivar com evidência antes de propor 02.
- Atualizar este estado ao concluir marcos; evidências detalhadas nas mudanças/arquivos, não duplicar checklist.
