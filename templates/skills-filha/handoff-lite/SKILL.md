---
name: handoff-lite
description: Gera um handoff para continuar o trabalho em outra sessão sem perder o fio — onde estamos, decisões, próximos passos e arquivos-chave. Acione quando o usuário disser "gera um handoff", "vou continuar depois/amanhã", "passa o bastão" ou quando uma sessão longa estiver perto do limite.
---

# Handoff

Um handoff é a ponte entre a sessão de hoje e a de amanhã: a próxima sessão do Claude retoma o trabalho lendo um único arquivo.

## Gerar

Crie `handoff-{AAAA-MM-DD}.md` na pasta do projeto (se o trabalho é de um projeto) ou em `outputs/` do workspace (se atravessa projetos — nunca na raiz), com estas 6 seções — curtas, objetivas:

1. **Contexto em 3 linhas** — o que é este trabalho e por que existe
2. **Onde estamos** — o que já foi feito, com caminhos dos arquivos
3. **Decisões tomadas** — e o porquê de cada uma, em 1 linha
4. **Próximos passos** — em ordem, o primeiro bem concreto
5. **Alertas** — o que evitar; erros que quase aconteceram neste trabalho
6. **Arquivos-chave** — tabela caminho × papel

Depois: atualize o CLAUDE.md do projeto com uma linha "**Handoff ativo:** `handoff-{data}.md`". Se havia handoff anterior, mova-o para `_obsoleto/`.

## Retomar (na sessão nova)

Peça ao Claude: **"leia o handoff ativo do projeto X e abra com um resumo curto do ponto em que paramos"**. Confira se esse resumo bate com a sua lembrança antes de seguir.
