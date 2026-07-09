# Tiers — o que cada um entrega, arquivo por arquivo

Regra de ouro: **na dúvida, o tier menor.** O caminho de upgrade fica documentado no guia de manutenção — crescer é fácil.

Nos exemplos abaixo, `{raiz}` é a pasta onde a skill foi ativada e `{workspace}` é o nome do mundo prioritário escolhido na entrevista (ex.: `trabalho/`, `pessoal/`, `cliente-x/`). Nomes de pastas: minúsculas, sem espaços, hifens.

---

## Starter

```
{raiz}/
├── CLAUDE.md               ← instruções-mãe (de templates/claude-md-raiz.md)
├── GUIA-DE-USO.md          ← como trabalhar aqui no dia a dia (gerado na Fase 5)
├── .rules/
│   ├── comunicacao.md      ← idioma, tom, como responder
│   ├── destino-de-arquivos.md
│   └── versionamento.md    ← nome-v{N} + _obsoleto/
└── {workspace}/
    ├── CLAUDE.md           ← contexto do mundo prioritário (de templates/claude-md-workspace.md)
    ├── projetos/           ← cada trabalho com começo-meio-fim vira uma pasta aqui
    ├── outputs/            ← trabalho avulso, sem projeto
    └── _obsoleto/          ← versões antigas — nunca apagar
```

- Os demais mundos citados na entrevista entram como linhas "(futuro)" na tabela **Workspaces** do CLAUDE.md da raiz (formato indicado no comentário do template).

### Variante achatada (padrão para mundo único)

Se a pessoa tem **um mundo só**, a proposta padrão do blueprint é a estrutura **achatada** — `projetos/`, `outputs/` e `_obsoleto/` direto na raiz, sem a camada `{workspace}/`. Ofereça a camada extra apenas se ela disse que outros mundos vêm em breve. Regras de construção da achatada:

1. **Um CLAUDE.md só** (na raiz): use `templates/claude-md-raiz.md` como base e incorpore dele o conteúdo do workspace — as seções "O que é este workspace" (vira "O que eu faço aqui") e "Cuidado com dados" (se houver sensibilidade) de `templates/claude-md-workspace.md`. Não gere o segundo CLAUDE.md.
2. **Remova a tabela "Workspaces"** — só mantenha uma linha "Workspaces futuros" se a entrevista mapeou outros mundos.
3. **Reescreva a regra de destino**: na achatada, `projetos/` e `outputs/` FICAM na raiz — a regra vira "trabalho mora em `projetos/{nome}/outputs/` ou em `outputs/`; fora dessas pastas, a raiz é só governança". Ajuste também `destino-de-arquivos.md` (remova o prefixo `{{workspace-1}}/`).

## Intermediário — tudo do Starter, mais:

```
{raiz}/
├── memoria/
│   └── MEMORIA.md          ← fatos e decisões que atravessam sessões (de templates/memoria.md)
├── _templates/
│   ├── template-workspace/ ← copiar para criar um mundo novo (de templates/template-workspace/)
│   └── template-projeto/   ← copiar para criar um projeto novo (de templates/template-projeto/)
├── .rules/
│   └── higiene.md          ← nada de arquivo solto na raiz; lixo tem destino
└── CHECKLIST-AUDITORIA.md  ← revisão quinzenal de 10 minutos (de templates/checklist-auditoria.md)
```

- O CLAUDE.md da raiz ganha a seção **"Mantenha este sistema atualizado"** (recursividade leve): ao fechar um trabalho, atualizar o CLAUDE.md do projeto; ao aprender algo durável, registrar em `memoria/MEMORIA.md`.

## Completo — tudo do Intermediário, mais:

```
{raiz}/
├── .claude/
│   └── skills/
│       ├── fechar-sessao-lite/   ← ritual de encerramento de sessão
│       ├── handoff-lite/         ← passar o bastão entre sessões
│       └── auditoria-lite/       ← auditoria estrutural quinzenal automatizada
└── {workspace}/
    └── .rules/                   ← regras específicas deste mundo (herdam da raiz)
```

- Hierarquia de regras em **3 níveis**: `{raiz}/.rules/` (valem sempre) → `{workspace}/.rules/` (contexto do mundo) → `projetos/{nome}/.rules/` (específicas do projeto). Nível mais específico adiciona, nunca contradiz; exceção documentada com justificativa. **Na variante achatada** o nível do meio não existe: use 2 níveis (raiz → projetos) e diga isso no blueprint.
- `{workspace}/.rules/` nasce com um `LEIA-ME.md` de 3 linhas (gere na construção): "Regras específicas deste mundo. Herdam e nunca contradizem as da raiz. Exemplo de uso: uma regra de confidencialidade só deste contexto." — assim a pasta não nasce vazia nem sem propósito.
- O CLAUDE.md da raiz ganha a seção **"Cadências"** com duas sugestões: revisão semanal (o que andou, o que trava) e auditoria quinzenal (via `auditoria-lite`).

---

## Regras de construção (Fase 3)

1. Crie primeiro as pastas, depois os arquivos.
2. Preencha TODOS os placeholders `{{...}}` com a ficha da entrevista. Placeholder sem resposta = pergunte ou remova a linha; **nunca deixe `{{...}}` no arquivo final**. Exceção: as cópias dentro de `_templates/` são esqueletos — elas **mantêm** os `{{...}}`.
3. Se a pessoa usa **Obsidian**: explique no GUIA-DE-USO como abrir a raiz como vault (quem cria a pasta `.obsidian/` é o próprio Obsidian na primeira abertura); links internos podem usar `[[wikilinks]]` — e dentro de tabelas markdown o pipe do wikilink precisa ser escapado (`\|`). Se **não** usa: links em markdown padrão, nenhuma referência a Obsidian nos arquivos gerados.
4. Se a pessoa quer **git**: pergunte **junto do blueprint** se `_obsoleto/` entra no histórico (recomende que sim — é o cofre de versões antigas). Na construção: `git init` na raiz; `.gitignore` mínimo (lixo de sistema: `.DS_Store`, `Thumbs.db`; mais `_obsoleto/` apenas se a pessoa optou por excluí-lo); um `LEIA-ME.md` de 1 linha dentro das pastas que nascem vazias (`projetos/`, `_obsoleto/`, `outputs/`) para que existam no git; e **um commit inicial após o test drive** (mensagem: "workspace inicial"). Se não quer git: nenhuma menção a git nos arquivos gerados.
5. Os comentários de construção (`<!-- ... -->`) existentes nos templates são instruções para VOCÊ — remova-os dos arquivos gerados.
6. Feche com o relatório: lista do que foi criado, uma linha de propósito por item.
