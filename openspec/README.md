# OpenSpec no StageRaster

Schema oficial spec-driven. Referências: https://openspec.dev/docs/quickstart e https://openspec.dev/docs/schemas/spec-driven .

- A única mudança ativa inicial é [bootstrap-render-output](changes/bootstrap-render-output/proposal.md), **proposta para revisão, não aprovada e não implementada**.
- O backlog ordenado está em [docs/CHANGE-BACKLOG.md](../docs/CHANGE-BACKLOG.md). Cada item tem ID, dependências, limite e aceite inicial. Criar os artefatos completos somente após arquivar a mudança anterior, confrontando as specs e o código reais. Não criar mudanças futuras ativas em lote.
- `openspec/specs/` descreve exclusivamente comportamento consolidado após Archive; neste checkout inicial está vazio. `openspec/changes/archive/` conterá histórico após primeira entrega. Git não guarda pastas vazias.
- Cada mudança: proposal.md, specs/<capability>/spec.md (delta ADDED/MODIFIED/REMOVED conforme necessário, requisitos SHALL/MUST e cenários), design.md quando necessário, tasks.md com checkboxes. Aprovação explícita antes de código.
- Verifique CLI local (`openspec --version`), inicialize integração do cliente escolhido sem sobrescrever artefatos, confira `openspec list`, `openspec status --change bootstrap-render-output` e `openspec validate bootstrap-render-output` conforme versão instalada. Não foi executada a CLI ao criar estes documentos via GitHub. Após aprovação, Apply sequencial, validação focada, evidências, Archive oficial. Não mover arquivos manualmente fingindo Archive.

## Próximo prompt (qualquer agente de código)

Leia AGENTS.md, README.md, docs/ARCHITECTURE.md, docs/VALIDATION.md e openspec/changes/bootstrap-render-output. Confira o estado do Git, as ferramentas e a integração OpenSpec disponíveis. Revise a proposta existente e suas hipóteses no ambiente real; valide seus artefatos e reporte qualquer ajuste necessário. Não implemente nada até minha aprovação explícita. Não inicie a mudança seguinte.
