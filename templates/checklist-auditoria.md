# Checklist de auditoria — 10 minutos a cada 15 dias
<!-- Tier Intermediário e Completo. Pode ser rodado manualmente ou pedido ao Claude: "roda o checklist de auditoria" -->

| # | Verificação | Como checar |
|---|-------------|-------------|
| 1 | Nenhum arquivo de trabalho solto na raiz | Olhar a raiz: só governança (CLAUDE.md, regras, guias, pastas) |
| 2 | Todo projeto ativo tem CLAUDE.md com estado atual recente | Abrir os projetos tocados na quinzena |
| 3 | Nenhuma versão duplicada fora de `_obsoleto/` | Procurar `-v1`, `-v2` convivendo na mesma pasta |
| 4 | As tabelas de projetos batem com as pastas que existem | Comparar cada tabela com o conteúdo real de `projetos/` |
| 5 | Memória atualizada com o que aconteceu de durável | Ler `memoria/MEMORIA.md`: falta algo da quinzena? |
| 6 | Nenhum `{{placeholder}}` órfão nos arquivos do sistema | Buscar por `{{` nos CLAUDE.md e regras — exceto dentro de `_templates/`, onde os `{{...}}` devem existir |
| 7 | Projetos concluídos marcados como concluídos | Tabela de projetos: status confere? |

**Achou problema?** Corrija na hora (são consertos de minutos) ou peça ao Claude: "corrige os itens 2 e 4 do checklist".
