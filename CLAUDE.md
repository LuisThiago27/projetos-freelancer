# CLAUDE.md — Meu Negócio de Freelancer

Regras e instruções para o Claude trabalhar neste projeto. Manter este arquivo enxuto (máx. 200 linhas): detalhes vão em outros arquivos e aqui fica só a referência.

## O que é este projeto

Negócio de freelancer do Luis: soluções digitais para **pet shops, banho e tosa em Valparaíso e região** (landing page com agendamento, CRM, automação de agendamentos e manutenção mensal).

## Arquivos de referência

| Arquivo | Conteúdo |
| --- | --- |
| [memória.md](memória.md) | Nicho, serviços, preços, tom do pitch, regras de negócio e histórico de alterações. **Ler antes de qualquer tarefa.** |

Ao criar novos arquivos importantes (templates, propostas, código de clientes), adicionar uma linha nesta tabela.

## Regras de trabalho

1. **Nunca inventar dados sobre um pet shop.** Se não souber, pesquisar; se não encontrar, não inserir.
2. **Nada vai para um cliente sem a revisão do Luis.** Entregar sempre como rascunho.
3. **Pitch:** seguir o tom definido em [memória.md](memória.md#tom-do-pitch) (máx. 120 palavras, foco no problema, terminar com pergunta simples).
4. **Manter memória.md atualizado:** toda nova regra, definição ou princípio de trabalho entra lá, com uma linha no "Histórico de alterações".
5. **Commits no GitHub:** sempre que uma nova funcionalidade for criada (ou uma regra/arquivo importante mudar), fazer um commit com mensagem clara em português e enviar (`git push`) para o repositório no GitHub.
6. **CLAUDE.md enxuto:** no máximo 200 linhas. Conteúdo longo vai para um arquivo próprio, referenciado na tabela acima.
7. **Handoff por contexto (hook global em `~/.claude/hooks/context_handoff.py`):** aos 150k tokens, criar/atualizar `status.md` na pasta do projeto. Aos 200k, não iniciar nada novo, terminar o pendente, atualizar `status.md` e pedir uma nova conversa. Ao abrir uma conversa nova, o `status.md` é carregado automaticamente.

## Git

- Repositório próprio desta pasta (não usar o git da pasta do usuário).
- Branch principal: `main`.
- Mensagens de commit: `tipo: descrição` (ex.: `feat: landing page do cliente X`, `docs: atualiza regras de pitch`).
- Nunca commitar senhas, tokens ou dados pessoais de clientes (usar `.gitignore`).
