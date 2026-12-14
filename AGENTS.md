# StageRaster — instruções de desenvolvimento

Projeto da Ideal Opposite. Estado inicial: documentação e proposta, sem código Rust. Leia [README](README.md), [produto](docs/PRODUCT.md), [arquitetura](docs/ARCHITECTURE.md) e [roadmap](docs/ROADMAP.md); para alterações de interface leia [UX](docs/UX.md); para mídia/GPU/saídas leia [validação](docs/VALIDATION.md). Leia a mudança ativa e apenas os documentos pertinentes.

## Fluxo de trabalho

- OpenSpec padrão spec-driven, perfil core quando disponível. Uma mudança ativa por vez; ordem em [CHANGE-BACKLOG](docs/CHANGE-BACKLOG.md). Explore sem escrever código quando houver dúvida; Propose com artefatos completos; aguarde aprovação explícita do mantenedor antes de Apply. Aplique diretamente as tarefas em sequência, marque apenas as concluídas e teste o comportamento alterado e as regressões relacionadas. Valide e Archive antes da próxima mudança. Não confunda backlog com aprovação.
- Não criar orquestradores, equipes de subagentes, megaentregas, automações paralelas ou presets de modelos. Prompts em linguagem natural e portáveis entre IDEs, agentes, modelos e provedores. Não depender do histórico do chat.
- Em retomada, confira branch, HEAD, alterações locais, versão do OpenSpec, aprovação, artefatos, tarefas, testes e bloqueios. Preserve trabalho de terceiros. Se mudar escopo materialmente, atualize proposta e peça revisão. Nunca arquive tarefas incompletas.
- Specs consolidadas em openspec/specs descrevem somente capacidades entregues. Backlog é intenção futura, nunca prova de implementação.
- Usar identificadores técnicos em sua grafia literal; documentação de engenharia em português, README público em inglês. Atualizar docs quando comportamento, comandos ou arquitetura mudarem. ADR para decisões caras de reverter; evidência com versão, GPU, SO, entrada, resultado e limitações.

## Engenharia e segurança operacional

- Rust como linguagem principal. Windows x64 primeiro; D3D11, GStreamer e egui são candidatos, não conclusões antes da prova de conceito. Não trocar stack aprovada nem adicionar dependências por conveniência.
- Manter um único processo inicialmente, módulos coesos e fronteiras testáveis. Render thread nunca espera disco, rede, decodificação, UI, locks longos ou banco; comandos e filas limitados, snapshots consistentes no frame boundary. Sem cópia GPU→CPU de quadro completo na rota acelerada, salvo fallback explícito e medido. Evitar unsafe fora de adaptadores FFI; justificar invariantes e ownership de texturas.
- Conteúdo e origem de vídeo são entradas não confiáveis. Validar dimensões, timestamps, limites, caminhos, falhas e reconexões. Não executar scripts vindos de mídia. Sem downloads de codecs/SDKs durante o show. Sem coleta remota por padrão.
- Nunca misturar preview e program. Saída só vai ao vivo por ação explícita; proteger blackout, configuração de saídas e operação em monitor errado. Fallback de entrada afeta só a layer, não a composição toda. Não considerar imagem estática sinal perdido. Priorizar playback linear e áudio sincronizado. Sem VJ avançado no MVP.
- Testes gráficos/manuais: usar máquinas de teste, saída de preview ou monitor isolado; não operar painel de evento real sem autorização. Quando ferramentas de controle de tela estiverem disponíveis, usá-las em fluxos que exigem interação; guardar evidência e distinguir simulação de hardware.
- UI desktop com identidade própria e interação familiar aos técnicos. Prototipação HTML/CSS/JS navegável para decisões maiores, não imagem estática; não usar WebView como motor de saída. Validar tarefas com operadores reais, contraste, teclado, estados de erro, prevenção e recuperação. Nenhuma aprovação estética substitui teste funcional.

## Qualidade local (a estabelecer na mudança inicial)

Não há Cargo.toml, hooks, scripts ou comandos do produto disponíveis ainda. Após bootstrap, registrar comandos reais em CONTRIBUTING.md. Usar rustfmt, Clippy, cargo test/build, Cargo.lock, toolchain fixada e hooks versionados: pre-commit rápido, somente arquivos staged, sem capturar unstaged; pre-push com checks amplos do escopo relevante. Não ignorar hooks; não executar suite completa em cada tarefa intermediária. Builds/testes de integração e hardware de acordo com risco e nos marcos. Sem GitHub Actions por padrão; Gitea Actions apenas runner próprio autorizado. Não instalar dependências globais, mudar configurações do cliente ou publicar releases sem autorização.

## Licenças

O objetivo é distribuição open source; a licença do StageRaster ainda precisa de aprovação. Não declarar projeto licenciado nem adicionar PolyForm automaticamente. Ver [licenciamento](docs/LICENSING.md). Não commitar SDK proprietário, DLL de terceiros, arquivos de clientes ou credenciais; verificar termos e atribuições antes de incorporar/distribuir qualquer dependência. NDI é adaptador opcional, nunca requisito de build do núcleo.
