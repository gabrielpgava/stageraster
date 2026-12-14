# Desenvolvimento e contribuições

StageRaster está em fase de planejamento. Não há executável, manifesto Cargo, ferramentas de build do produto nem distribuição pública disponíveis. A licença open source será decidida antes da abertura de contribuições externas e releases. Não submeta código de terceiros sem direitos de uso.

## Preparação local

1. Clone o repositório e leia AGENTS.md, docs/ROADMAP.md e a mudança ativa.
2. Confira a versão instalada do OpenSpec com `openspec --version`. Se ausente, siga https://openspec.dev/docs/installation. Inicialize/atualize a integração do cliente escolhido conforme https://openspec.dev/docs/setup, preservando config e mudanças existentes. Preferir perfil core. Não instalar ferramentas de agente específicas no repositório.
3. Para o primeiro spike Windows x64, verificar Rust stable via rustup, componentes rustfmt/Clippy, alvo MSVC, Windows SDK e Visual Studio Build Tools com C++/MSVC. Registrar versões reais, GPU/driver e disponibilidade antes do Apply. A prova GStreamer terá pré-requisitos próprios.
4. Para desenvolvimento em macOS/Linux, será possível editar docs e testar módulos portáveis após existirem; não alegar que um build nativo Windows ou D3D11 foi validado nesses sistemas. Preferir máquina Windows de laboratório com GPU física; VM sem GPU adequada não comprova performance.

## Fluxo e qualidade

Uma mudança por vez: Explore se necessário, Propose, revisão/aprovação, Apply sequencial, testes focados, validação e Archive. Ver [OpenSpec](openspec/README.md). Commits pequenos e coesos; não alterar arquitetura sem motivo, não iniciar outro recurso automaticamente. Atualizar tarefas e evidências, registrar SHA testado e bloqueios.

Comandos previstos, somente depois de o workspace existir:
- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets -- -D warnings` (ajustar features/targets compatíveis e documentar)
- `cargo test -p <crate>` para testes focados
- `cargo test --workspace` e `cargo build --release` nos marcos apropriados
- `openspec validate <change-id>` com a CLI efetivamente instalada.

A primeira mudança deve registrar os comandos finais reais e instalar hooks locais leves (pre-commit rápido e pre-push com checks amplos). Hooks não podem incluir unstaged nem exigir rede. Não criar CI hospedado como padrão. Avaliar Gitea runner próprio somente se autorizado.

## Validação e operação

Usar fixtures sintéticas ou autorizadas, nunca filmagens/clientes reais no repositório. Ver [VALIDATION](docs/VALIDATION.md). Para GUI, percorrer jornadas em execução real (incluindo computer use se disponível), capturar evidências; para saída, capture board, NDI, Spout e GPU, testes em equipamento representativo são indispensáveis nos respectivos marcos. Reportar claramente o que não foi executado.

Não enviar release, instalador, SDK proprietário ou binários sem revisão da licença e autorização do mantenedor.
