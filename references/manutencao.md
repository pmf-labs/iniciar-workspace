# Guia de uso — conteúdo-base

Na Fase 5, gere o arquivo `GUIA-DE-USO.md` na raiz do workspace usando esta estrutura, adaptando ao tier construído e ao vocabulário da pessoa. Corte as seções que não se aplicam ao tier.

---

## Seções do guia gerado

### 1. Seu sistema em 5 linhas
O que existe, onde cada coisa mora, e a regra número um: **todo arquivo tem um lugar certo — e o Claude sabe qual é**.

### 1b. Como pedir as coisas no dia a dia
3 a 5 exemplos de pedidos reais calibrados ao perfil da pessoa (use o vocabulário dela), mostrando que ela não precisa decorar nada — ex.: "cria um projeto para a proposta do cliente X", "salva essa análise no lugar certo", "o que ficou pendente da última vez?".

### 2. Rotina de higiene (10 minutos por semana)
- Algum arquivo nasceu fora do lugar? Mova (ou peça ao Claude: "arruma os arquivos fora do lugar").
- Algum trabalho terminou? Marque o projeto como concluído no CLAUDE.md dele.
- *(Intermediário+)* Aprendeu algo que vale lembrar mês que vem? Registre em `memoria/MEMORIA.md`.
- *(Intermediário)* A cada 15 dias, rode o `CHECKLIST-AUDITORIA.md` — ou peça: "roda a auditoria do checklist".
- *(Completo)* A cada 15 dias, invoque `/auditoria-lite` — ela cobre e substitui o checklist manual.

### 3. Gatilhos — quando atualizar o quê
| Aconteceu | Faça |
|-----------|------|
| Novo trabalho com começo-meio-fim | Nova pasta em `projetos/` com CLAUDE.md próprio *(Intermediário+: copie de `_templates/template-projeto/`)* |
| Nova versão de um arquivo | Guarde a versão atual em `_obsoleto/` e só então salve a nova (`nome-v2`, `nome-v3`…) |
| Decisão importante tomada | Registre no CLAUDE.md do projeto *(Intermediário+: e em `memoria/MEMORIA.md` se atravessar projetos)* |
| Novo "mundo" na sua vida | *(Starter: monte com o Claude do zero · Intermediário+: copie `_templates/template-workspace/`)* |
| Fim de uma sessão longa de trabalho | *(Completo: invoque `/fechar-sessao-lite`)* |
| Vai continuar amanhã ou em outra máquina | *(Completo: invoque `/handoff-lite`)* |

### 4. Quando crescer de tier
Sinais de que é hora: você esquece decisões entre sessões (→ memória, Intermediário); cria workspaces/projetos com frequência (→ templates, Intermediário); usa todo dia e sente falta de ritual de fechamento (→ Completo).
Como crescer: rode `/iniciar-workspace` de novo na mesma pasta e diga que quer o upgrade — a skill detecta o que já existe e **adiciona apenas o que falta, sem tocar no seu conteúdo**.

### 5. Como atualizar a skill
Inclua no guia o endereço do repositório: `https://github.com/pmf-labs/iniciar-workspace` — é de lá que vêm as atualizações.
- Baixou por ZIP: baixe novamente e substitua a pasta `iniciar-workspace` inteira, onde quer que ela esteja (em `.claude/skills/` ou solta na pasta do workspace).
- Clonou com git: `git pull` dentro da pasta da skill. *(Incluir esta linha só se a pessoa usa git.)*
- As novidades de cada versão: CHANGELOG.md no repositório.

### 6. Se algo quebrar
Peça ao Claude: "leia o GUIA-DE-USO.md e o CLAUDE.md da raiz e me diga o que está fora do padrão". O sistema é autodescritivo — qualquer sessão nova do Claude consegue entendê-lo lendo esses dois arquivos.

---

## Upgrade — regras para a skill (quando reinvocada sobre workspace existente)

Se o preflight detectar um workspace já construído por esta skill (existe `CLAUDE.md` na raiz + `GUIA-DE-USO.md`):

1. Pergunte se a pessoa quer **upgrade de tier**, **ajuste** ou **um workspace novo em outra pasta**.
2. No upgrade: leia o que existe (o tier atual se deduz do que está construído), apresente um blueprint só do **delta** (o que será adicionado), e construa apenas o que falta. Nunca sobrescreva CLAUDE.md, memória ou conteúdo do usuário — se um arquivo precisar de seção nova, adicione a seção, preservando o resto.
3. **Regenere o `GUIA-DE-USO.md`** para o tier novo — as seções de rotina, gatilhos e upgrade mudam de tier. Preserve personalizações que a pessoa tenha feito no guia (compare antes de substituir).
