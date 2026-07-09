# Regra — Versionamento (inegociável)

**Aqui, versão não se perde: nada é gravado por cima sem uma cópia guardada.**

1. **Nomes:** `meu-relatorio-v1.ext` → tudo minúsculo, palavras ligadas por hifens, número da versão no fim. Sem datas no nome, sem "final", sem "novo".
2. **Nova versão:** a atual desce para `_obsoleto/` antes; só então a nova entra no lugar, com o número seguinte (`-v2`, `-v3`…). Use a `_obsoleto/` mais próxima do arquivo: a do projeto para arquivos de projeto, a do workspace para trabalho avulso.
3. **`_obsoleto/` é um arquivo morto intocável:** de lá nada sai e nada se apaga.
4. **Fora do lugar ativo, só a versão atual:** a pasta de trabalho mantém apenas a versão vigente de cada arquivo; todas as anteriores vivem em `_obsoleto/`.

O motivo da rigidez: gravar por cima de um arquivo sem cópia é o único jeito de perder trabalho para sempre. Esta regra fecha essa porta.
