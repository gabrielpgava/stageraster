# UX operacional — desktop StageRaster

Estado: direção de produto a prototipar e validar. Interface familiar a quem usa Resolume, sem copiar identidade visual, código ou ativos. Ambiente: operador em mesa técnica, tela às vezes pequena (1366×768 mínimo de layout a testar), segundo monitor/LED, iluminação baixa, pressão de tempo e uso prolongado. Funções críticas em uma ação, controles avançados aparecem conforme seleção. Tema escuro próprio, alta legibilidade, ícones com rótulos, contraste, foco e teclado, estados não dependem apenas de cor. Densidade profissional; não usar layout genérico de ERP ou dashboard.

## Workspace

- Topo: projeto, configuração de composição, mapping, saídas, status de FPS/drops/áudio, blackout e freeze claramente separados.
- Preview e Program lado a lado ou dockáveis; borda, rótulo e indicadores distintos. Preview não altera áudio/saída. Modo editar ao vivo explicitamente indicado; opção de preparar e aplicar configuração.
- Grid central com decks, layers horizontais e colunas de cues, miniaturas, duração/estado/áudio. Clique/atalho dispara (modo armado); selecionar/inspecionar sem disparar por ação distinta e consistente. Cabeçalho da layer: nome, opacity, mute, stop, lock, grupo. Cabeçalho de coluna: disparo conjunto explícito. Clip ativo, pronto, carregando, indisponível e erro distinguíveis por texto/ícone.
- Browser de mídia/entradas/geradores: painel inferior/lateral dockável, favoritos/pastas recentes, busca, drag-and-drop de múltiplos arquivos. Sem transferir arquivo ou abrir diálogo de codec. Ao importar em slot vazio, preparar sem alterar program; ao substituir clip ativo, confirmação ou preparação segura. Thumbnail assíncrona; não bloquear saída.
- Inspector contextual: posicionamento, playback, volume, loop/hold/retorno; automação apenas para entrada compatível; parâmetros de gerador; avançados recolhidos.
- Permitir redimensionar painéis, salvar layout, zoom do grid e canvas, ocultar áreas não usadas. UI em pt-BR/inglês como direção; strings externalizáveis. Não confundir resolução da janela com resolução da composição.

## Transformação de clip

No preview editar por handles com snap, manter proporção, arrastar, crop, giro, numérico X/Y/W/H em pixels e reset. Presets Fit (contain), Fill (cover com crop), Stretch e Original (1:1); 9 âncoras. Mostrar área real da composição/slice e safe area opcional. Preservar transform por clip; não modificar o mapping global. Undo/redo de edição, não de eventos externos/passagem do tempo. Alterações em program só conforme política de live edit; testar com logos transparentes e vídeo de proporção diferente.

## Mapping

Workspace separado, visual e preciso: telas/monitores à esquerda, composição/input selection e output transformation em abas/painéis, lista de slices à direita e inspector. Zoom/pan, grids e snap de bordas/módulos, multiseleção, duplicar/espelhar/rotacionar, alinhar, distribuir, teclas de ajuste em pixels. Criação por resolução manual ou quantidade de placas (ex. 6×4 de 192×192 = 1152×768). Input e output não podem ser confundidos: labels de source, coords e resolução. Exibir sobreposição, clipping, áreas fora do monitor, monitor desconectado; permitir overlap intencional com aviso. Sugestão de packing usa dimensões reais, permite revisão; nunca aplicar automaticamente se couber errado. Rotear layer/comp; mapear painel central institucional e laterais com fundo. Presets reutilizáveis, test cards com IDs/coordenadas e teste 1:1. Mudança estrutural não aplica ao program até confirmação em modo protegido. Warp/mascara/edge blending são expansão posterior.

## Entrada inteligente

Ao arrastar NDI/Spout/capture, selecionar origem, visualizar e armar. Auto mostra input quando válida e retorna ao que está abaixo quando sem sinal ou preta; não selecionar outro deck/clip. Normal e Luma Key são independentes de Auto. Configurar limiar (nível + percentual de área), debounce preto/retorno, timeout de perda, ROI, transição e override. Sugestão inicial a validar: 5% luminância, 98% pixels escuros, 500 ms de confirmação de preto, 150 ms de retorno e timeout 500 ms–2 s por origem; nunca ativar universalmente por padrão. Mostrar 'Aguardando sinal', 'Ao vivo', 'Preto detectado', 'Sinal perdido', 'Manual'; apresentar medidor/estado e ação imediata de override. Cenas escuras intencionais e apresentações estáticas devem ter controle. Áudio de entrada desligado por padrão.

## Jornadas de aceite

| Jornada | Meta proposta de UX |
|---|---|
| Importar MP4 recebido, encaixar, conferir e disparar | Sem conversão, outro aplicativo ou configuração de GPU; a partir de arquivo pronto, até 4 ações principais sem contar navegação de pasta, medir tempo em teste |
| Configurar painel central + dois laterais | Criar 3 slices com tamanho real, rotas e destinos; verificação com test card sem tentativa e erro; alvo inicial ≤5 min em operador familiar após primeira configuração |
| Apresentador conecta/desconecta | Armar uma vez; retorno automático ao fundo; override em uma ação; imagem estática não desaparece |
| Vídeo termina | Retorno/hold/loop configurável; duração restante legível; fundo contínuo sem blackout involuntário |
| Acionar blackout e restaurar | Ação imediata com estado evidente e prioridade; não modificar cues; restaurar conteúdo conforme política clara |
| Arquivo/monitor ausente | Feedback específico, localizar/reassociar sem perder configuração; program não invade outro monitor |
| Encerrar/reabrir sessão | Recuperar projeto, mas saída permanece segura até habilitação |

Antes de implementar UI principal: protótipo HTML/CSS/JS navegável em docs/prototypes ou artefato de revisão, usando referências públicas de workflows profissionais. Deve simular grid, importação, seleção, posicionamento, mapping e automação, sem afirmar que renderiza vídeo real. Revisão pelo mantenedor e tarefas com 2–3 operadores quando possível; registrar ações/tempo/erros, ajustes e limitações. Após aprovação transferir para UI nativa; testar teclado, resize, DPI, foco, interações críticas em hardware. Computer use quando disponível complementa, não substitui validação humana.
