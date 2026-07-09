# Regra — Higiene do workspace
<!-- Tier Intermediário e Completo. Instrução ao construtor: no arquivo gerado, remova as menções a recursos que o tier construído não inclui (ex.: /auditoria-lite fora do Completo). -->

Sujeira acumulada vira ruído nas respostas do Claude — um workspace bagunçado contamina o próprio assistente que deveria ajudar.

- **Nada de arquivo solto na raiz** — a raiz é só governança (CLAUDE.md, regras, guias)
- **Projeto terminou?** Marcar como concluído no CLAUDE.md do projeto (não apagar a pasta)
- **Arquivo temporário ou rascunho abandonado?** Apagar ou mover para `_obsoleto/` — não deixar "para depois"
- **Download, export ou material de referência?** Mover para o projeto a que serve; se não serve a nenhum, questionar se precisa existir
- **A cada 15 dias:** rodar o `CHECKLIST-AUDITORIA.md` (ou `/auditoria-lite`, no tier Completo)
