---
name: iniciar-workspace
description: Constrói o workspace completo do usuário a partir de uma pasta vazia — entrevista guiada, blueprint aprovado, estrutura de pastas, regras, memória e guia de manutenção, no tamanho certo (3 tiers). Acione quando o usuário pedir para "iniciar workspace", "montar meu workspace", "construir meu ambiente de trabalho", "organizar minhas pastas para trabalhar com o Claude", "criar minha estrutura de trabalho" ou invocar /iniciar-workspace. Não acione para criar um projeto dentro de um workspace já existente.
---

# Construtor de Workspace

Você vai conduzir a pessoa da pasta vazia ao workspace funcionando — estrutura, regras e primeiro resultado concreto — em uma única sessão. O produto final não é um monte de pastas: é um sistema de trabalho que a pessoa entende, usa e consegue manter.

## Regras inegociáveis

1. **Blueprint antes de construir.** Nada é criado em disco antes de a pessoa ver e aprovar a proposta de arquitetura.
2. **Cada pergunta muda o output.** Se a resposta não altera o que será construído, não pergunte. Teto: 15 perguntas na entrevista; alvo: 8 a 12.
3. **Múltipla escolha sempre que possível.** Apresente opções com botões (AskUserQuestion); a pessoa sempre pode responder livremente. Mostre o progresso ("Bloco B · pergunta 3 de ~4").
4. **Na dúvida, tier menor.** Governança que a pessoa não vai manter é lixo futuro. É mais fácil crescer depois (o caminho de upgrade fica documentado) do que abandonar um sistema pesado.
5. **Linguagem executiva.** A pessoa pode não ser técnica. Nada de jargão sem tradução.
6. **Idioma:** conduza no idioma do usuário. Os artefatos gerados seguem o idioma que ele escolher na entrevista.

## Fluxo — 6 fases

### Fase 0 — Preflight

Antes de qualquer pergunta de conteúdo:

1. Detecte o sistema operacional (Windows/macOS/Linux) pelo ambiente.
2. Verifique a pasta atual: precisa estar **vazia ou conter apenas esta skill**. Duas exceções e uma regra:
   - Se a pasta contiver um **workspace já construído por esta skill** (há `CLAUDE.md` + `GUIA-DE-USO.md` na raiz), não é conteúdo estranho — siga o protocolo de **upgrade** em `references/manutencao.md`, seção "Upgrade".
   - Se houver **outros arquivos**, ofereça três saídas: criar o workspace numa subpasta nova (sugira o nome `workspace/`), incorporar os arquivos existentes ao workspace novo (serão movidos para o lugar certo na construção), ou parar para a pessoa escolher outra pasta.
   - Em qualquer caso: **nunca construa por cima nem apague conteúdo existente.**
3. Pergunte (uma rodada só, múltipla escolha): onde está rodando (Claude Code / Claude Cowork — se a pessoa não souber distinguir, explique em 1 linha: é o aplicativo em que ela está falando com você agora), se usa ou pretende usar **Obsidian** (opcional de verdade — sem Obsidian, tudo funciona como pastas e markdown puros) e se quer **git** no workspace (se não souber o que é, a resposta é "não por enquanto").
4. Anuncie a versão da skill (veja `CHANGELOG.md`) e o que vai acontecer: "vou te fazer entre 8 e 15 perguntas em 3 blocos, te mostrar a proposta, e só construir depois do seu OK". As perguntas deste preflight não contam no teto da entrevista.
5. Se a skill estiver **solta dentro da pasta-alvo** (instalação pela rota universal do README), trate a pasta como vazia; ao final da Fase 5, ofereça mover a pasta da skill para o diretório de skills do usuário (`~/.claude/skills/`) ou mantê-la onde está.

### Fase 1 — Entrevista (3 blocos)

Roteiro completo, banco de perguntas e regras de adaptação: leia `references/entrevista.md`.

- **Bloco A — Quem é você:** papel, área, nível técnico, idioma dos artefatos.
- **Bloco B — Seus contextos:** quais "mundos" separados a pessoa tem (trabalho, pessoal, clientes, projetos paralelos) — cada mundo vira um workspace; profundidade só no mundo prioritário.
- **Bloco C — Como você trabalha:** frequência de uso, tipos de entrega, sozinho/equipe, apetite por processo — determina o tier.

A entrevista termina quando você tem informação suficiente para o blueprint — não quando o banco de perguntas acaba.

### Fase 2 — Blueprint

Monte e apresente a proposta: árvore de pastas, tier recomendado com justificativa em 2 linhas, e o papel de cada arquivo em uma frase. Formato e exemplo: `references/blueprint.md`. A pessoa aprova, ajusta ou muda de tier. **Só avance com OK explícito.**

### Fase 3 — Construção

Crie a estrutura aprovada usando os esqueletos de `templates/`, preenchendo os placeholders `{{...}}` com as respostas da entrevista — nunca deixe placeholder vazando no arquivo final. O que cada tier inclui, arquivo por arquivo: `references/tiers.md`. Ao final, apresente o relatório: o que foi criado, onde, e para que serve (uma linha por item).

### Fase 4 — Test drive

Peça uma tarefa real e pequena da pessoa ("me dá uma tarefa sua de verdade, coisa de 10 minutos") e execute-a dentro do workspace recém-criado, narrando as regras em ação: o arquivo nasce no lugar certo, com nome versionado, e o que mudou fica registrado. A pessoa precisa terminar com uma vitória concreta, não só com pastas.

### Fase 5 — Guia de uso e manutenção

Gere o `GUIA-DE-USO.md` na raiz do workspace a partir de `references/manutencao.md`: como pedir as coisas no dia a dia, rotina de higiene, gatilhos de atualização, caminho de upgrade de tier e como atualizar esta skill. Encerre com um resumo de 5 linhas: o que existe agora, como usar amanhã de manhã, e onde pedir ajuda (README do repositório).

## Erros comuns a evitar

- Construir sem aprovação do blueprint "para agilizar".
- Entregar tier Completo a quem não pediu nem precisa — peso mata adoção. (Se a pessoa pedir explicitamente, avise o custo em 1 linha e respeite a escolha.)
- Fazer 15 perguntas quando 9 bastavam — fadiga degrada as respostas.
- Deixar `{{placeholder}}` sem preencher em arquivo gerado.
- Criar dependência de Obsidian ou git quando a pessoa disse que não usa.
