---
name: fechar-sessao-lite
description: Ritual de encerramento de uma sessão de trabalho — inventário do que foi tocado, conferência de lugar certo e de versão, atualização da memória do projeto e resumo final. Acione quando o usuário disser "fecha a sessão", "encerra por aqui", "terminamos por hoje" ou equivalente.
---

# Fechar sessão

Encerramento em 5 passos. O objetivo: a sessão termina sem deixar bagunça e sem perder o que foi aprendido.

1. **Inventário** — liste os arquivos criados ou modificados nesta sessão (pela própria conversa; se incerto, pergunte).
2. **Higiene** — para cada arquivo: está no lugar certo (projeto → `projetos/{nome}/outputs/`; avulso → `outputs/`)? O nome segue `descricao-v{N}`? A versão anterior foi para `_obsoleto/`? **Corrija na hora o que estiver fora** — são consertos de segundos.
3. **Memória de projeto** — para cada projeto tocado: atualize a seção "Estado atual" do CLAUDE.md dele (onde estamos, próximos passos) e registre decisões tomadas na tabela.
4. **Memória durável** — a sessão produziu algum aprendizado que vale além deste projeto (preferência do usuário, decisão de método)? Registre em `memoria/MEMORIA.md`, uma linha.
5. **Resumo final** — 5 linhas no chat: o que foi feito, onde está, o que ficou pendente, qual o próximo passo, e se algo precisa de decisão do usuário.

**Não faça:** relatórios longos (5 linhas bastam) · inventar tarefas novas que ninguém pediu · apagar qualquer coisa.
