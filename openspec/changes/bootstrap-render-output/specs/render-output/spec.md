## ADDED Requirements

### Requirement: Explicit monitor selection and activation

O aplicativo SHALL enumerar adaptadores e monitores disponíveis, identificar destino e habilitar uma saída fullscreen sem borda somente após seleção explícita.

#### Scenario: Valid isolated display

- **WHEN** o operador seleciona uma tela de teste válida e confirma a habilitação
- **THEN** o padrão de teste aparece apenas nessa tela, sem bordas nem elementos da UI, com coordenadas e dimensões corretas.

#### Scenario: No valid destination

- **WHEN** não há destino válido ou a criação da janela/device falha
- **THEN** a aplicação apresenta diagnóstico e não redireciona o conteúdo para o monitor primário.

### Requirement: Continuous synthetic rendering

O aplicativo SHALL produzir um padrão sintético determinístico em D3D11 na saída escolhida, com relógio monotônico e sem I/O bloqueante no caminho de renderização; SHALL registrar cadência e métricas possíveis.

#### Scenario: Reference 60 Hz output

- **WHEN** a prova é executada em GPU física e monitor 60 Hz qualificados por pelo menos 10 minutos
- **THEN** o padrão permanece contínuo, não há hang/crash ou exposição da UI, e o relatório contém p95/p99 de frametime e cadência/misses medidos, com a meta de 16,67 ms por frame e desvios documentados.

### Requirement: Safe blackout and shutdown

O aplicativo SHALL disponibilizar blackout de prioridade superior ao padrão e encerramento limpo sem depender de I/O ou ações de outra fonte.

#### Scenario: Operator blackout

- **WHEN** o operador aciona blackout
- **THEN** a saída fica preta no próximo frame apresentável e restaura o padrão apenas após comando explícito, sem mudar de monitor.

#### Scenario: Controlled shutdown

- **WHEN** a prova é encerrada
- **THEN** a janela de saída fecha, os recursos GPU são liberados e o programa não altera permanentemente os modos de vídeo do sistema.

### Requirement: Destination failure containment

O aplicativo SHALL detectar erro de device/output e desconexão de destino, interromper a saída de forma segura, sinalizar o motivo e não redirecionar conteúdo automaticamente.

#### Scenario: Display disconnect

- **WHEN** a tela de teste é removida enquanto o padrão é apresentado
- **THEN** a saída para, o controle continua responsivo ou termina de modo controlado com diagnóstico, e nenhum outro monitor recebe a saída.

#### Scenario: Device creation failure

- **WHEN** a criação ou apresentação da swapchain retorna erro irrecuperável
- **THEN** a aplicação reporta o erro, libera recursos e não entra em loop de retry ilimitado.
