---
name: auditoria-lite
description: Vistoria estrutural do workspace — arquivos fora do lugar, versões duplicadas, CLAUDE.md desatualizado, placeholders órfãos e tabelas divergentes das pastas reais. Acione quando o usuário disser "roda a auditoria", "faz uma vistoria no workspace", "confere se está tudo no lugar" — ou sugira a cada 15 dias.
---

# Auditoria do workspace

Verificação de integridade estrutural em 7 checagens. A vistoria olha a estrutura, não o mérito do conteúdo: o mapa precisa bater com o terreno.

## Checagens

| # | O quê | Como |
|---|-------|------|
| 1 | Arquivo de trabalho solto na raiz | Listar a raiz; só governança pode morar lá |
| 2 | Versões duplicadas fora de `_obsoleto/` | Buscar padrões `-v1`, `-v2` convivendo na mesma pasta |
| 3 | Placeholder órfão | Buscar `{{` em CLAUDE.md, regras e guias — exceto dentro de `_templates/`, onde os `{{...}}` devem existir |
| 4 | Tabela de projetos × pastas reais | Comparar as tabelas dos CLAUDE.md com o que existe em `projetos/` |
| 5 | Projeto ativo sem estado atual recente | CLAUDE.md de projeto com "Estado atual" claramente defasado |
| 6 | Memória parada | `memoria/MEMORIA.md` sem registro há mais de 30 dias com trabalho acontecendo |
| 7 | Pasta `_obsoleto/` ausente onde deveria existir | Workspaces e projetos ativos precisam do arquivo morto de versões |

## Relatório

Apresente uma tabela: checagem · resultado (OK / problema encontrado) · conserto proposto. Consertos triviais (mover arquivo, criar pasta faltante): proponha e execute com um OK do usuário. Consertos de conteúdo (atualizar estado de projeto): liste para o usuário decidir.

**Nunca** apague nada durante a auditoria — o destino de tudo é `_obsoleto/` ou o lugar certo.
