# iniciar-workspace

**Skill de Claude Code que constrói o seu ambiente de trabalho do zero** — a partir de uma pasta vazia, ela entrevista você, propõe uma arquitetura e monta tudo: estrutura de pastas, regras, memória e guia de manutenção, no tamanho certo para o seu momento.

Você saiu de um workshop de IA entendendo o que o Claude pode fazer — e travou na pasta vazia. Esta skill resolve exatamente isso.

## O que ela faz

Ao digitar `/iniciar-workspace` numa pasta vazia, o Claude conduz você por 6 fases:

1. **Preflight** — detecta seu sistema e pergunta o essencial do ambiente (Obsidian e git são opcionais de verdade)
2. **Entrevista** — 8 a 15 perguntas de múltipla escolha, em 3 blocos: quem é você, quais são os seus contextos de trabalho e como você trabalha
3. **Blueprint** — o Claude mostra a arquitetura proposta ANTES de criar qualquer coisa; você aprova ou ajusta
4. **Construção** — pastas, arquivos de instrução (CLAUDE.md), regras e templates, tudo preenchido com as suas respostas
5. **Test drive** — você dá uma tarefa real sua e o Claude a executa dentro do workspace novo, mostrando o sistema em ação
6. **Guia de manutenção** — como manter o sistema vivo e como crescer quando você precisar de mais

## Os 3 tamanhos

A entrevista mede o seu momento e recomenda um tier — na dúvida, o menor. Crescer depois é fácil; abandonar um sistema pesado é o destino de quem começa grande demais.

| Tier | Para quem | O que entrega |
|------|-----------|---------------|
| **Starter** | Primeiro contato, sem hábito ainda | Estrutura de pastas + CLAUDE.md + 3 regras essenciais + guia de uso |
| **Intermediário** | Já usa com frequência | Starter + memória persistente + templates de novos workspaces/projetos + checklist de auditoria |
| **Completo** | Uso intenso, vários contextos | Intermediário + skills de fechamento de sessão, handoff e auditoria + hierarquia de regras em 3 níveis |

## Pré-requisitos

- **Claude Code** (terminal, VS Code ou app desktop) ou **Claude Cowork**
- Windows ou macOS
- Obsidian e git: opcionais — a skill pergunta e respeita a sua resposta

## Instalação

A skill é uma pasta. Instalar = colocar essa pasta no lugar onde o Claude procura skills.

### Rota 1 — Download do ZIP (recomendada para quem não usa git)

1. Nesta página do GitHub, clique no botão verde **Code** → **Download ZIP**
2. Extraia o ZIP. Você terá uma pasta chamada `iniciar-workspace-main` — **renomeie para** `iniciar-workspace`
3. Mova a pasta para o diretório de skills do seu usuário:
   - **Windows:** `C:\Users\SEU_USUARIO\.claude\skills\iniciar-workspace`
   - **macOS:** `/Users/SEU_USUARIO/.claude/skills/iniciar-workspace`
   - Se a pasta `.claude\skills` não existir, crie as duas em sequência: primeiro `.claude` (no Explorer do Windows, digite o nome como `.claude.` — o ponto final desaparece), depois `skills` dentro dela. Pelo terminal (PowerShell no Windows, Terminal no Mac), um comando resolve: `mkdir "$HOME/.claude/skills"`
4. Pronto. A skill fica disponível em qualquer pasta que você abrir no Claude Code.

### Rota 2 — git clone (para quem usa git)

```bash
git clone https://github.com/pmf-labs/iniciar-workspace.git "$HOME/.claude/skills/iniciar-workspace"
```

### Rota 3 — universal (funciona em qualquer ambiente, inclusive Claude Cowork)

Se as rotas acima não funcionarem no seu ambiente: baixe o ZIP (Rota 1, passos 1–2) e coloque a pasta `iniciar-workspace` **dentro da própria pasta vazia** onde o workspace vai nascer. Depois peça ao Claude:

> "Leia o arquivo SKILL.md da pasta iniciar-workspace e siga as instruções dele para construir meu workspace."

Funciona em qualquer lugar em que o Claude leia arquivos. Ao final, a skill pergunta se você quer mover a pasta para o local definitivo de skills ou mantê-la ali.

## Como usar

1. Crie uma pasta vazia onde o seu workspace vai morar (ex.: `Documentos/Workspace`)
2. Abra o Claude Code (ou Cowork) **nessa pasta**
3. Digite: `/iniciar-workspace`
4. Responda à entrevista, aprove o blueprint e receba o workspace pronto — com uma primeira tarefa sua já executada dentro dele

## Atualização

- **Rota ZIP:** baixe o ZIP novamente e substitua a pasta `iniciar-workspace` inteira
- **Rota git:** `git pull` dentro da pasta da skill

A skill anuncia a própria versão no início de cada execução; as novidades de cada versão estão no [CHANGELOG](CHANGELOG.md).

## Estrutura deste repositório

```
iniciar-workspace/
├── SKILL.md            ← a skill (fluxo das 6 fases)
├── references/         ← roteiro da entrevista, tiers, blueprint, manutenção
├── templates/          ← esqueletos genéricos que a skill preenche com as suas respostas
├── README.md           ← este arquivo
├── CHANGELOG.md
└── LICENSE             ← MIT
```

## Licença

[MIT](LICENSE) — use, adapte e distribua à vontade.

---

*Distribuída como material de apoio de workshops de IA. Dúvidas e sugestões: abra uma [issue](../../issues).*
