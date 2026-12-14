## Context

Projeto novo. Rust confirmado; D3D11/DXGI propostos porque a segunda mudança precisa interoperar com superfícies do decoder e a saída Windows. O ambiente real e toolkit ainda não foram validados. A primeira prova usa padrão estático/animado simples, não GStreamer, FFmpeg ou interface final.

## Goals / Non-Goals

**Goals:** executável mínimo, seleção segura de destino, render contínuo, contadores, recuperação controlada de erro/hotplug, build/checks reproduzíveis.
**Non-Goals:** player, compositor multi-layer, UI final, mapping, cross-platform, drivers customizados, processadora, CI hospedada.

## Decisions (propostas)

1. Rust stable/MSVC, toolchain fixada após verificar versão suportada; iniciar com um crate executável e módulos pequenos (app, output, diagnostics) ou workspace mínimo somente se útil. Cargo.lock commitado. Evitar abstração de backend genérica prematura.
2. windows-rs para DXGI/D3D11. Enumerar adapters e outputs incluindo identificação, coords físicas e refresh; documentar DPI awareness. Device no adaptador selecionado; criar janela sem borda com swapchain no monitor explicitamente escolhido, não usar seleção por índice persistido apenas. Avaliar flip model/vsync e tratamento de occlusion. Software adapter/WARP só diagnóstico e rotulado, não qualifica GPU física.
3. Loop de render com clock monotônico, test pattern determinístico (cores, checker e linhas 1 px, identificador da saída), estado seguro black → habilitação explícita. Comandos start/stop/blackout via controle mínimo (argumento/teclas ou janela de controle), aplicados no frame boundary; sem I/O de disco no hot path. Não exigir toolkit UI na prova.
4. Métricas de frame time CPU, present cadence e GPU quando timestamps disponíveis, sem inventar dado; reportar média/p95/p99 e frames perdidos apenas com método definido. Log local rotativo ou bounded; medir release build, baseline sem outros layers. Hotplug: invalidar destino e parar somente a saída; não mover para primário; reconexão requer seleção/habilitação explícita nessa entrega. Device removed: fechar output seguramente, erro recuperável e instrução, sem loop infinito.
5. Encapsular COM/unsafe, documentar thread affinity, lifetime, error codes e shutdown. Não chamar APIs D3D11 de threads concorrentes sem sincronização aprovada. Guardar ADR-001 com alternativa wgpu e evidência; reavaliar antes do decode se faltar interop.
6. Hooks leves versionados: pre-commit staged-only com whitespace/conflicts e rustfmt no staged sem misturar unstaged; pre-push checks Rust amplos pertinentes em modo read-only. Não criar GitHub Actions.

## Risks / Trade-offs

- Multi-GPU, drivers/Windows SDK, D3D11 device removed, DPI e refresh: somente teste real qualifica. Mac ou ambiente sem GPU permite documentação/testes puros, não aceita a saída.
- Seleção/blackout: nunca cobrir monitor de controle por fallback; saída de teste somente em tela isolada e autorizada. Test pattern não aparece automaticamente sem escolha explícita.
- Present bloqueante e window message pump: manter controle responsivo, investigar cadence e evitar busy spin; uma saída basta nesta mudança. Múltiplas saídas e interop serão validadas depois.
- Bibliotecas e license grant: registrar versões/licenças, não distribuir executável nem aceitar contribuição externa antes da decisão da licença.

## Migration / Rollback

Sem dados existentes. Remover/encerrar executável não modifica SO nem configs do monitor; não persistir modo de vídeo global. Se o destino perder conexão, manter estado seguro e notificar. Sem instalador.

## Open Questions

Qual GPU física e monitor estarão disponíveis? Qual versão de Rust/windows-rs/SDK funciona no alvo? Qual método de GPU timestamp/present será verificável? Registrar no Explore/Apply autorizado e não inventar resultados.
