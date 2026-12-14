## 1. Preparação e decisão

- [ ] 1.1 Confirmar aprovação explícita da proposta; registrar revisão/escopo. Conferir CLI OpenSpec, Rust, alvo MSVC, SDK e GPU/monitor disponíveis; reportar bloqueios sem simular.
- [ ] 1.2 Registrar versões, dependências/licenças candidatas e plano de teste isolado; manter decisão de licença do projeto pendente se não autorizada.
- [ ] 1.3 Inicializar menor projeto Rust com toolchain/lockfile e comandos de build; registrar instruções reais em CONTRIBUTING.md.
- [ ] 1.4 Configurar rustfmt, Clippy, testes e hooks locais leves, checar staged parcial; sem CI hospedada.

## 2. Saída gráfica

- [ ] 2.1 Enumerar adaptadores e outputs DXGI e testar seleção/erros; identificar GPU física e WARP separadamente.
- [ ] 2.2 Criar device, janela sem borda e swapchain no destino explícito; tratar DPI e coords, iniciar em estado seguro.
- [ ] 2.3 Renderizar padrão conhecido e animado leve com relógio monotônico; verificar pixels/identificação na saída.
- [ ] 2.4 Implementar comandos mínimos start/blackout/restore/close e evitar bloqueios no render loop.
- [ ] 2.5 Implementar contenção de erro, desconexão, shutdown e diagnóstico; não mover output para primário.

## 3. Evidência e revisão

- [ ] 3.1 Medir build release em monitor isolado por 10 min; registrar p95/p99, cadence/misses, hardware/driver e limites; testar blackout, unplug e falha simulada de criação.
- [ ] 3.2 Rodar testes focados e checks locais obrigatórios; revisar ownership/unsafe e diff. Registrar resultado real, SHA e pendências.
- [ ] 3.3 Registrar ADR-001 com alternativa, razões, resultados e condições de revisão. Atualizar README/CONTRIBUTING com comandos observados; nenhuma promessa de vídeo ainda.
- [ ] 3.4 Verificar todos os requisitos da mudança e executar validação OpenSpec. Se hardware indispensável não disponível, manter tarefa aberta. Arquivar somente após aceite e evidência; não iniciar próxima mudança automaticamente.

## Evidência atual

Nenhuma tarefa executada. Proposta escrita via GitHub em 14/12/2026. CLI, build, GPU e monitor não verificados. Aprovação do mantenedor pendente.
