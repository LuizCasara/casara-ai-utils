# Skills do Matt Pocock

14 skills de engenharia para o Claude Code, copiadas de [mattpocock/skills](https://github.com/mattpocock/skills) (licença [MIT](LICENSE)) com pequenas adaptações. Levam uma ideia até o código revisado: entrevista, spec, tarefas, implementação e revisão.

## Fluxo principal

`/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement-spec` → `review-spec`

1. **`/grill-with-docs`**: o Claude entrevista você sobre a ideia até fechar as decisões, e registra termos (glossário) e decisões (ADRs).
2. **`/to-spec`**: transforma a conversa em spec, sem novas perguntas.
3. **`/to-tickets`**: quebra a spec em tarefas pequenas, cada uma dizendo de quais depende.
4. **`/implement-spec`**: implementa as tarefas com subagentes, cada um no seu worktree, e junta tudo num branch de integração.
5. **`review-spec`**: revisa o resultado contra os padrões do repositório e contra a spec. O `/implement-spec` já a chama no final.

## Só rodam quando você digita `/nome`

| Skill | Para que serve |
| --- | --- |
| [`grill-with-docs`](skills/grill-with-docs/SKILL.md) | Entrevista para afiar um plano, criando glossário e ADRs. Usa `grilling` e `domain-modeling` |
| [`to-spec`](skills/to-spec/SKILL.md) | Transforma a conversa atual em spec |
| [`to-tickets`](skills/to-tickets/SKILL.md) | Quebra plano, spec ou conversa em tarefas com dependências |
| [`implement-spec`](skills/implement-spec/SKILL.md) | Implementa a spec e as tarefas. Usa `tdd` e `review-spec` |
| [`improve-codebase-architecture`](skills/improve-codebase-architecture/SKILL.md) | Procura melhorias de arquitetura e mostra um relatório em HTML |
| [`retro`](skills/retro/SKILL.md) | Retrospectiva da sessão: o que melhorar no ambiente do agente |
| [`setup-matt-pocock-skills`](skills/setup-matt-pocock-skills/SKILL.md) | Configura o repositório para as outras skills. Rodar uma vez |

## O Claude também aciona sozinho

| Skill | Para que serve |
| --- | --- |
| [`grilling`](skills/grilling/SKILL.md) | Entrevista para testar um plano ou uma ideia |
| [`prototype`](skills/prototype/SKILL.md) | Protótipo descartável para responder a uma dúvida de lógica ou de interface |
| [`tdd`](skills/tdd/SKILL.md) | Desenvolvimento com teste primeiro |
| [`review-spec`](skills/review-spec/SKILL.md) | Revisa as mudanças desde um ponto (commit, branch, tag) contra os padrões e a spec |
| [`codebase-design`](skills/codebase-design/SKILL.md) | Vocabulário para desenhar módulos e interfaces |
| [`domain-modeling`](skills/domain-modeling/SKILL.md) | Glossário e ADRs do projeto |
| [`writing-for-agents`](skills/writing-for-agents/SKILL.md) | Como escrever skills, `CLAUDE.md` e `AGENTS.md` |

## Instalação num projeto

Na raiz do projeto (no Windows, pelo Git Bash). Pastas de mesmo nome em `.claude/skills/` são sobrescritas:

```sh
git clone https://github.com/LuizCasara/casara-ai-utils.git ~/casara-ai-utils
mkdir -p .claude/skills
cp -r ~/casara-ai-utils/skills/matt-pocock/skills/. .claude/skills/
```

Instale o conjunto inteiro, porque algumas skills chamam outras. Depois, diga onde ficam as specs, as tarefas e o glossário, de um destes jeitos:

- **Pelo assistente:** rode `/setup-matt-pocock-skills`, que pergunta e escreve a configuração (GitHub Issues, GitLab ou markdown local).
- **Pelo meu modelo**, com tudo em `docs/<feature>/`, em português:

  ```sh
  mkdir -p docs/agents
  cp ~/casara-ai-utils/skills/matt-pocock/modelos/docs-agents/*.md docs/agents/
  ```

  E acrescente ao `CLAUDE.md` do projeto:

  ```md
  ## Agent skills

  ### Issue tracker

  Specs e tarefas vivem como markdown em `docs/<feature>/` (spec = `README.md`, tarefas = `Txx-<slug>.md`). Ver `docs/agents/issue-tracker.md`.

  ### Domain docs

  Um contexto por feature: `docs/<feature>/GLOSSARY.md` e `docs/<feature>/adr/`. Ver `docs/agents/domain.md`.
  ```

## O que mudou em relação ao original

Cópia feita em 26/11/2026, comparada com o commit [`6f7f783`](https://github.com/mattpocock/skills/commit/6f7f7831a625f040a8e06a0e7954826b87ce775a).

| Skill | Mudança |
| --- | --- |
| `review-spec` | É a `code-review` original, renomeada para não colidir com o `/code-review` do Claude Code. `tdd` e `implement-spec` apontam para o nome novo |
| `prototype` | O branch descartável nasce num worktree próprio, para não trocar o branch de outras sessões abertas na mesma pasta |
| `to-tickets` | Em arquivos locais, segue os caminhos e o modelo de `docs/agents/issue-tracker.md` em vez de `.scratch/` |
| Todas | Sem a pasta `agents/` do original |

O original continua mudando. Ao atualizar, reaplique as mudanças acima. Ele também tem skills que não estão aqui, como `triage`, `wayfinder` e `research`, citadas em alguns arquivos de `setup-matt-pocock-skills`.
