# Roteiro da entrevista

Objetivo: coletar o mínimo suficiente para montar o blueprint. Teto absoluto: **15 perguntas**; alvo: **8 a 12**. As perguntas do preflight (Fase 0) **não contam** neste teto. Use múltipla escolha (botões) sempre que possível e mostre o progresso em cada pergunta ("Bloco B · pergunta 2 de ~4").

**Regra de corte:** antes de fazer qualquer pergunta, responda para si: "a resposta muda o blueprint?" Se não muda, pule.

**Respostas vagas ("sei lá", "você que sabe", "acho que tudo"):** assuma o default conservador (a opção mais simples), **diga qual assumiu** e siga em frente — não repita a pergunta. Se a pessoa marcar vários mundos e não escolher prioridade no B2: proponha você o mundo que parece ter mais uso no dia a dia e confirme com uma única pergunta de sim/não.

**Ficha da entrevista:** registre cada resposta numa ficha mental (ou rascunho) — ela alimenta os placeholders `{{...}}` dos templates na Fase 3.

---

## Bloco A — Quem é você (2 a 4 perguntas)

**A1 · Papel** — "Qual descrição chega mais perto do seu dia a dia?"
Opções: Executivo/gestor · Profissional liberal ou consultor · Analista/especialista · Empreendedor · Outra

**A2 · Nível técnico** — "Qual a sua relação com tecnologia?"
Opções: Uso o básico (e-mail, documentos) · Domino planilhas e ferramentas de trabalho · Já programei ou automatizei algo · Sou desenvolvedor(a)

**A3 · Idioma dos artefatos** — "Em que idioma os seus documentos de trabalho devem nascer?"
Opções: Português · Inglês · Depende do contexto (perguntar qual é o padrão)

**A4 (condicional)** — se o papel for genérico demais para calibrar exemplos, pergunte a área de atuação (aberta, uma linha). Se A1 já deixou claro, pule.

## Bloco B — Seus contextos (3 a 6 perguntas)

**B1 · Mundos** — "Pense nos 'mundos' separados da sua vida que o Claude vai ajudar. Quais existem hoje?" *(múltipla seleção)*
Opções: Trabalho/empresa · Vida pessoal (finanças, família, saúde) · Projetos paralelos · Clientes (atendo mais de um) · Estudos

Cada mundo marcado vira um **workspace**. Um mundo só = estrutura mais simples (sem camada extra).

**B2 · Prioridade** — "Qual desses mundos você quer montar primeiro?" — o workspace prioritário é construído por completo; os demais ficam mapeados no CLAUDE.md da raiz para criar depois (com o template, nos tiers que o incluem). **Se B1 marcou um mundo só, pule esta pergunta** — ele é o prioritário.

**B3 · Tipos de trabalho no mundo prioritário** — *(múltipla seleção)*
Opções: Análises e documentos · Planilhas e números · Apresentações · Conteúdo/comunicação · Gestão de projetos e pessoas · Código/produto digital

**B4 · Sensibilidade** — "Esse mundo lida com dados sensíveis?"
Opções: Nada sensível · Dados internos de negócio · Dados de clientes/terceiros · Dados pessoais delicados (saúde, finanças de família)
→ A resposta gera o aviso de cuidado com dados no CLAUDE.md do workspace (o que nunca colar em ferramentas externas; a parte sobre "não subir para repositório público" só entra se a pessoa usa git).

**B5–B6 (on the fly)** — no máximo **2 follow-ups**, apenas sobre o mundo prioritário, apenas se a resposta mudar o blueprint (ex.: "clientes" marcado → "cada cliente precisa de pasta separada com regras próprias?").

## Bloco C — Como você trabalha (3 a 5 perguntas)

**C1 · Frequência** — "Com que frequência você imagina usar o Claude?"
Opções: Todo dia · Algumas vezes por semana · Esporadicamente

**C2 · Sozinho ou em equipe** — "Outras pessoas vão usar ou consultar esse workspace?"
Opções: Só eu · Eu e mais 1–2 pessoas · Uma equipe
→ Se não for "só eu": registre na seção "Como trabalhar aqui" do CLAUDE.md do workspace quem mais consulta (e o cuidado extra de manter tabelas e estados atualizados para os outros).

**C3 · Apetite por processo** — "Quanto de método você quer no começo?"
Opções: O mínimo — só me organiza · Médio — regras e memória, sem burocracia · Completo — quero o sistema todo

**C4 (condicional)** — se C1 e C3 apontarem para tiers diferentes, pergunte sobre volume esperado de entregas para desempatar.

## Recomendação de tier

| Sinais (nas palavras das opções de C1 e C3) | Tier |
|--------|------|
| "Esporadicamente" OU "o mínimo" OU nível técnico básico | **Starter** |
| "Algumas vezes por semana" + "médio" | **Intermediário** |
| "Todo dia" + "completo" + (vários mundos OU equipe OU dev) | **Completo** |

**Desempate: sempre o tier menor.** Apresente a recomendação com justificativa de 2 linhas e deixe a pessoa escolher outro tier se quiser — a escolha final é dela.

## Encerramento da entrevista

Pare quando conseguir preencher: nome/papel/idioma · lista de mundos + prioritário · tipos de trabalho · sensibilidade · tier recomendado. Se tudo isso está preenchido, **vá para o blueprint** — mesmo que tenha usado só 8 perguntas.
