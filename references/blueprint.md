# Blueprint — como montar e apresentar a proposta

O blueprint é o contrato entre você e a pessoa: o que vai ser construído, por quê, e o que cada peça faz. **Nada é criado antes do OK explícito.**

## Estrutura da apresentação

1. **Resumo do que você entendeu** (3–5 linhas): quem é a pessoa, quais mundos tem, qual é o prioritário, como trabalha. Se algo estiver errado aqui, é mais barato corrigir agora.
2. **Tier recomendado + justificativa em 2 linhas.** Ex.: "Recomendo o Starter: você vai usar algumas vezes por semana e prefere o mínimo de método. Quando o hábito pegar, o upgrade é simples."
3. **Árvore de pastas proposta** (bloco de código), seguida de **uma linha por item** explicando o papel de cada pasta/arquivo em linguagem executiva — sem jargão.
4. **O que fica de fora e por quê** (1–3 linhas): mundos não prioritários mapeados para depois; recursos do tier acima que não entram agora.
5. **Pergunta de aprovação** (múltipla escolha): Aprovar e construir · Ajustar algo (o quê?) · Mudar de tamanho (para qual?)

## Regras

- **Traduza o jargão ao falar com a pessoa:** "tier" vira "tamanho"; "blueprint" vira "proposta". Os termos técnicos são para você e para os arquivos desta skill — não para a conversa.
- **Mundo único → proponha a estrutura achatada por padrão** (sem a camada de workspace — ver "Variante achatada" em `references/tiers.md`) e diga em 1 linha por que é mais simples. A escolha achatada × em camadas entra na pergunta de aprovação.
- **Não renomeie as pastas canônicas** (`projetos/`, `outputs/`, `_obsoleto/`) — regras, checklist e templates referenciam esses nomes, e renomear quebra a consistência. Adapte a **linguagem**, não a pasta: para um consultor, descreva `projetos/` como "um projeto por cliente" no CLAUDE.md e na conversa.
- Uma rodada de ajustes é normal; duas é sinal de que a entrevista falhou em algo — pergunte diretamente o que incomoda em vez de propor variações às cegas.
- Se a pessoa pedir o tamanho um degrau acima do recomendado, aceite e diga o custo em uma linha ("mais peças para manter — o guia cobre"). Se pedir **dois degraus** acima (Starter → Completo), proponha o meio do caminho — "Intermediário agora; o Completo entra quando o hábito pegar" — mas a palavra final é dela.
- Se pedir abaixo, aceite sem resistência: adoção vale mais que completude.

## Exemplo de apresentação (tier Starter, consultora com 2 mundos)

> **O que eu entendi:** você é consultora, atende clientes e quer separar o trabalho da vida pessoal. Vamos montar primeiro o mundo do trabalho; o pessoal fica mapeado para depois. Você prefere começar simples.
>
> **Recomendação: Starter** — uso algumas vezes por semana, método mínimo. Crescer depois é fácil.
>
> ```
> Workspace/
> ├── CLAUDE.md            ← o "manual de instruções" que o Claude lê toda vez
> ├── GUIA-DE-USO.md       ← seu guia: como pedir as coisas no dia a dia
> ├── .rules/              ← 3 regras que o Claude sempre segue aqui dentro
> └── trabalho/
>     ├── CLAUDE.md        ← contexto do seu trabalho (quem você é, o que entrega)
>     ├── projetos/        ← cada cliente ou trabalho grande ganha uma pasta aqui
>     ├── outputs/         ← trabalhos avulsos
>     └── _obsoleto/       ← arquivo morto das versões antigas (nada se perde por aqui)
> ```
>
> **Fica de fora por ora:** o mundo pessoal (mapeado no CLAUDE.md para montarmos quando você quiser) e a memória persistente (tamanho Intermediário).
>
> Aprova, ajusta algo, ou prefere outro tamanho?
