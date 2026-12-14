# StageRaster — visão e requisitos de produto

Estado: intenção de produto, não funcionalidades entregues. Desenvolvido pela Ideal Opposite. Aplicativo desktop de produção visual ao vivo; usuários iniciais: técnicos de LED, operadores de vídeo e cerimonial. Validação com operadores e equipamentos reais antes de uso crítico.

## Problema

Em eventos, vídeos institucionais chegam minutos antes da exibição. Converter previamente para DXV ou outro codec não é sempre possível. O operador precisa abrir o arquivo original e disparar sem etapas adicionais, sem afetar os demais painéis. Precisa ainda mapear módulos de LED, posicionar conteúdo rapidamente, receber apresentações/câmeras e manter fundos contínuos sem depender de loops gigantes.

## Princípios

1. Operação familiar: clips em slots, colunas de cues, layers, decks, preview e program; foco na tarefa e não na quantidade de efeitos.
2. Reprodução linear confiável: MP4/H.264 original; hardware quando suportado, fallback transparente e diagnosticável; sem conversão obrigatória, sem promessas de compatibilidade universal.
3. Mapping como recurso central: composição, input selection e output mapping independentes. Rotas por composição/layer/grupo, múltiplas telas/processadoras, resolução real, pixel-perfect e presets.
4. Entradas inteligentes: vídeo recebido automaticamente aparece quando uma entrada armada tem sinal e conteúdo válido; ausência/preto revela a layer abaixo; controle manual sempre prevalece. Sem IA.
5. Fundos procedurais: shaders com parâmetros simples e presets reaproveitáveis; qualidade visual com orçamento GPU.
6. Offline, sem conta, sem serviços externos para uso básico. A saída de vídeo não depende da interface responder. Não coletar telemetria remota por padrão.

## Escopo v0.1 (piloto)

- Composição de resolução configurável; imagens PNG/JPEG (alpha, orientação), vídeo linear com áudio, play/pause/restart, loop/uma vez/hold/retorno ao fundo, volume e mute. Importação por drag-and-drop e diálogo; arquivos vinculados, sem cópia/conversão obrigatória. H.264/MP4 8-bit 4:2:0 primeiro; outros formatos conforme matriz testada. VFR, rotação, aspect ratio e color range tratados corretamente ou avisados.
- Clips/layers/colunas/decks, ativação simples, stop por layer, opacidade, blend normal, fade/crossfade, preview separado, program, mídia recente, busca e browser interno. Sem reverse/scratching/BPM. Um clip ativo por layer; sobreposição temporária limitada em transições.
- Transformação visual no canvas: Fit/Fill/Stretch/Original, centro/9 âncoras, arrastar, resize, crop, giro, campos numéricos em pixels, preservar proporção, snap, reset e undo/redo de edição; distinguir transformação do clip da transformação da saída.
- Mapping retangular e múltiplos monitores fullscreen sem borda, origem do slice, destino em pixels, escala e recorte, espelhamento, rotação, presets, teste de coordenadas/cores. Cadastro de tamanho de módulos, multiplicação linhas/colunas, posicionamento manual e sugestão de empacotamento sem sobreposição inadvertida. Não comandar processadoras físicas no MVP.
- Geradores: cor sólida, gradiente, ondas, partículas, geometria e fundo temático como presets. Controles de velocidade, paleta, escala, densidade, intensidade, seed; resolução independente do arquivo.
- Entradas: Spout, placa de captura, NDI (SDK opcional e licenciado conforme termos). Seleção de origem, preview, reconexão, indicação de sinal, formato e latência. Áudio de entradas configurável, desligado por padrão para evitar feedback; validar separadamente.
- Luma key (remove pixels escuros) e automação de sinal/preto (oculta a layer inteira, sem remover pixels isolados). Armamento explícito, limiar e persistência configuráveis, histerese, escolha cut/fade, override manual, status visível. Falha de origem não deve desligar fundo.
- Salvamento versionado de projetos/presets, autosave separado, recuperação de arquivo ausente e saída desconectada, proteção de program, blackout/freeze, logs e diagnósticos locais.

## Evolução após piloto

Warp 4 pontos, máscaras poligonais e edge blending para projeção, importação conservadora de presets XML do Resolume (arquivos de teste autorizados), H.265/AV1 e demais formatos conforme compatibilidade, texto/QR/cronômetro, cue list de cerimonial, MIDI/OSC, Spout output. Priorizar conforme uso e não desenvolver automaticamente.

## Fora de escopo inicial

Clone integral do Resolume, compatibilidade DXV/FFGL, criação de codec, playback reverso/scrubbing de alta precisão, beat matching, editor nodal de shaders, DMX de pixels, timecode, edição/transcodificação de vídeo, cloud, multiusuário, execução de shaders arbitrários sem isolamento, controle de firmware/processadoras. Não copiar código, ativos, ícones ou marca do Resolume.

## Critérios de sucesso (metas, não resultados)

- Em máquina de referência qualificada, 1080p30/60 e 4K30 H.264, saída 60 Hz, mapping representativo e fundo simples; medir p95/p99 de frametime, drops, CPU/VRAM, latência de disparo e A/V. Qualificar 4K60 separadamente. Alvos numéricos e metodologia em VALIDATION.
- Operador familiar com clips consegue importar um vídeo, conferir preview, posicionar, disparar e retornar ao fundo sem converter nem abrir outro software.
- Uma perda de entrada armada revela o fundo sem afetar os demais destinos e reconecta sem interação, salvo override.
- Projeto volta após reinício com rotas e mídia recuperáveis; nenhuma janela/configuração de UI aparece por engano na saída. Não afirmar que é show-ready até os testes de campo.
