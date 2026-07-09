# {{nome-da-raiz}} — Instruções-mãe

> Este arquivo é lido pelo Claude no início de toda conversa nesta pasta. Ele descreve quem sou, como trabalho e as regras da casa. Regra de nível mais específico (workspace, projeto) adiciona contexto, mas não contradiz o que está aqui.

## Quem sou eu

{{nome}}, {{papel-e-area}}. {{uma-linha-sobre-como-uso-o-claude}}.

## Como falar comigo

- Meus documentos nascem em **{{idioma}}**
- {{preferencias-de-comunicacao — ex.: seja direto; traduza jargão técnico; uma pergunta por vez}}

## Workspaces

| Workspace | Para que serve | Situação |
|-----------|----------------|----------|
| `{{workspace-1}}/` | {{proposito-do-workspace-1}} | Ativo |
<!-- Instrução ao construtor: adicione uma linha por mundo futuro mapeado na entrevista, no formato: | (futuro) nome | propósito | Mapeado | — se não houver, remova este comentário. -->


## Regras da casa

As regras completas vivem em `.rules/`. As três inegociáveis:

1. **Todo arquivo tem um lugar certo.** Trabalho de um projeto mora em `{{workspace-1}}/projetos/{nome}/outputs/`; trabalho avulso mora em `{{workspace-1}}/outputs/`. Nunca salvar na raiz.
2. **Nenhuma versão se perde.** Antes de salvar uma versão nova, a anterior vai para a `_obsoleto/` mais próxima (a do projeto, ou a do workspace para trabalho avulso). Nomes: `descricao-v1`, `descricao-v2`…
3. **Toda informação tem um endereço único.** Quando ela precisar aparecer em outro contexto, aponte para o original em vez de copiar — cópias divergem com o tempo.

## Mantenha este sistema atualizado
<!-- Seção incluída a partir do tier Intermediário -->

Ao final de cada trabalho relevante: atualize o CLAUDE.md do projeto (estado atual e próximos passos). Ao aprender algo durável sobre {{nome}} ou sobre como trabalhar: registre em `memoria/MEMORIA.md`. Um sistema que descreve o passado atrapalha mais do que ajuda — mantenha-o fiel ao presente.

## Cadências
<!-- Seção incluída apenas no tier Completo -->

| Ritmo | O quê |
|-------|-------|
| Semanal | Revisão rápida: o que andou, o que travou, o que vem |
| Quinzenal | `/auditoria-lite` — saúde estrutural do workspace |
