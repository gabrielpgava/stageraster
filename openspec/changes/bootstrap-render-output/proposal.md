# Bootstrap render output

Status: **proposto, aguardando revisão/aprovação; sem implementação.**

## Why

O risco técnico principal é construir interface/mapping sobre um motor que não consiga manter uma saída gráfica contínua. Antes de vídeo ou UI completa, precisamos de um pequeno executável Rust no Windows com GPU física, saída identificável, padrão de teste e diagnóstico suficiente para medir o caminho de render.

## What Changes

- Inicializar o menor projeto Rust executável, toolchain e checks locais reproduzíveis.
- Enumerar adaptadores DXGI e monitores, selecionar destino de forma explícita, criar device D3D11 e swapchain fullscreen sem borda, renderizar padrão sintético pixel-alinhado.
- Manter saída independente de ações de controle, limitar filas e registrar frametime, missed presents quando mensuráveis e falhas.
- Implementar saída segura, blackout e fechamento limpo; desconexão não promove saída ao monitor primário.
- Documentar evidência da máquina Windows e ADR inicial; se D3D11 não atender, revisar proposta antes de trocar backend.

## Capabilities

### New Capabilities

- `desktop-foundation`: build Rust local, hooks, diagnóstico e verificação.
- `render-output`: seleção explícita, output contínuo com test pattern, estados seguros e medição.

### Modified Capabilities

Nenhuma; repositório novo, sem specs consolidadas.

## Impact

Cria apenas fundação, prova gráfica e documentação. Dependências candidatas: windows-rs, tracing (se necessário), Rust/MSVC e Windows SDK. Verificar licenças antes de dependências. Primeira prova em Windows x64 com GPU física. Não inclui decode, áudio, interface final, layers, mapping/slices, NDI/Spout, shaders temáticos ou instalador. Não modificar configurações externas sem autorização. O mantenedor precisa escolher licença antes de contribuição/release, sem adoção automática.
