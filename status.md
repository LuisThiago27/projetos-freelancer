# Status — handoff de conversa

Atualizado em 08/12/2026, ao atingir ~216k tokens de contexto.

## Objetivo atual
Montar a base de trabalho do negócio de freelancer (pet shops, banho e tosa em Valparaíso e região). Ainda não há projeto de cliente em andamento.

## Já feito
- `memória.md`: nicho, serviços, preços, tom do pitch, regras e histórico. Ler antes de qualquer tarefa.
- `CLAUDE.md`: 7 regras de trabalho e convenções de git.
- Repositório próprio da pasta, branch `main`, ligado a https://github.com/LuisThiago27/projetos-freelancer. O login no GitHub funciona daqui, então dá para fazer push direto.
- Claude Code no terminal instalado (v2.1.339) em `C:\Users\luis.sena\.local\bin` (já no PATH).
- Context7: servidor MCP `context7` com chave de API (em `~/.claude.json`) e skill `context7-mcp`. O plugin antigo `context7@context7-marketplace` está desativado em `~/.claude/settings.json`.
- Pesquisa da autenticação na API do Mercado Livre (OAuth 2.0), feita pelo Context7. Respondida no chat e não salva em arquivo.
- Hook global de handoff: script `~/.claude/hooks/context_handoff.py`, ligado em `~/.claude/settings.json` (SessionStart startup|clear, UserPromptSubmit, PostToolUse). Testado com dados simulados e já disparou nesta conversa.

## Em andamento
Pedido novo, ainda não iniciado (chegou depois do limite de 200k): instalar o Claude Code via SSH no servidor da Hostinger. O comando `curl -fsSL <https://claude.ai/install.sh> | bash` não funcionou. Os `< >` em volta da URL provavelmente vieram junto ao copiar e quebram o comando.

## Próximos passos
1. Confirmar com o usuário que, nesta conversa nova, o `status.md` foi carregado automaticamente. Isso valida o hook na prática.
2. Ajudar com a instalação na Hostinger. Pedir a mensagem de erro exata e o tipo de plano: hospedagem compartilhada pode não permitir o instalador; VPS deve permitir. Sugerir primeiro o comando sem `< >`: `curl -fsSL https://claude.ai/install.sh | bash`.

## Decisões e regras combinadas
- Nada vai para um cliente sem a revisão do Luis. Nunca inventar dados de pet shop.
- A cada nova funcionalidade ou mudança importante: commit em português (`tipo: descrição`) e `git push`.
- Novas regras e definições vão para `memória.md`, com linha no histórico.
- `CLAUDE.md` com no máximo 200 linhas, só referenciando outros arquivos.
- `status.md` é por pasta/projeto, nunca global.

## Pendências e dúvidas para o usuário
- "CRM de pacientes" na tabela de serviços: trocar por "clientes" ou "pets"? Ainda sem resposta.
- O `status.md` deve ir para o GitHub ou ficar só local (`.gitignore`)? Por ora está sendo commitado.
