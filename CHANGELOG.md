# Changelog

Todas as mudanças relevantes desta skill são registradas aqui.
Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/); versionamento [SemVer](https://semver.org/lang/pt-BR/).

## [1.0.1] — 2026-07-09

### Corrigido (rodada 2 de testes com usuários simulados)
- Upgrade de tier agora é detectado no preflight (workspace existente não é mais tratado como "pasta ocupada").
- Pasta não-vazia ganhou a terceira saída natural: incorporar os arquivos existentes ao workspace novo.
- Upgrade regenera o guia de uso para o tier novo, preservando personalizações.
- Regra clara para pedido de tamanho dois degraus acima do recomendado.
- Defaults documentados para respostas vagas na entrevista.
- Instruções de instalação no Windows mais claras para quem nunca criou pasta oculta.
- Ajustes de consistência em templates (destino do `_obsoleto/` mais próximo, conteúdo de pasta de projeto, hierarquia na variante achatada).

## [1.0.0] — 2026-07-09

### Adicionado
- Primeira versão pública da skill.
- Fluxo completo em 6 fases: preflight → entrevista em 3 blocos → blueprint → construção → test drive → guia de manutenção.
- 3 tiers de entrega: Starter, Intermediário e Completo.
- Templates genéricos: CLAUDE.md (raiz, workspace e projeto), regras essenciais, template de novo workspace e de novo projeto.
- Skills-filha do tier Completo: `fechar-sessao-lite`, `handoff-lite` e `auditoria-lite`.
- Suporte a Windows e macOS; Claude Code e Claude Cowork; Obsidian e git opcionais.
