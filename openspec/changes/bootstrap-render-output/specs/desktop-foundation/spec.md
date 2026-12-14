## ADDED Requirements

### Requirement: Reproducible local Rust bootstrap

O projeto SHALL permitir que um desenvolvedor em Windows x64 com toolchain e SDK documentados faça build do executável de prova a partir de checkout limpo, com versões e comandos locais reproduzíveis.

#### Scenario: Clean checkout build

- **WHEN** o desenvolvedor configura os pré-requisitos documentados e executa os comandos registrados
- **THEN** o build termina com sucesso e o executável pode iniciar sem serviço de rede ou dependência proprietária opcional.

### Requirement: Local quality checks

O projeto SHALL fornecer checks de formatação, lint, testes focados e hooks locais, sem modificar alterações unstaged, exigir CI hospedado ou usar rede após bootstrap.

#### Scenario: Staged and unstaged changes

- **WHEN** um arquivo possui mudanças staged e unstaged e o pre-commit é executado
- **THEN** o hook verifica somente o conteúdo staged pertinente, não inclui conteúdo unstaged e bloqueia uma falha verificável.

### Requirement: Explicit diagnostic evidence

A prova SHALL informar ambiente, adaptador, versão, configuração da saída e métricas disponíveis sem apresentar valores simulados como medidos.

#### Scenario: GPU metrics unavailable

- **WHEN** uma métrica de GPU não pode ser obtida no ambiente
- **THEN** o diagnóstico a marca indisponível e preserva os demais dados, sem alegar validação de hardware.
