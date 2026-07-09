# Regra — Destino de arquivos (inegociável)

**Todo arquivo tem um lugar certo. Nenhum trabalho é salvo na raiz.**

Na hora de gravar qualquer arquivo, decida:

1. **Pertence a um projeto?** → `{{workspace-1}}/projetos/{nome-do-projeto}/outputs/`
2. **É trabalho avulso deste mundo?** → `{{workspace-1}}/outputs/`
3. **É regra ou instrução do sistema?** → `.rules/` ou CLAUDE.md — esse é o único tipo de arquivo que pode ficar na raiz

Se o lugar certo não existe ainda (projeto novo), criar a pasta ANTES de salvar — nunca "salvar em qualquer lugar para arrumar depois".
