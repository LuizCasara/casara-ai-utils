# Issue tracker: docs do próprio repo

Specs e tarefas vivem como markdown em `docs/`, uma pasta por feature. Não se usa GitHub Issues nem `.scratch/`.

## Convenções

- **Uma feature por pasta:** `docs/<feature>/`. Features grandes podem ter subpastas por parte.
- **A spec** é o `README.md` da pasta (ideia + decisões). A pasta raiz de uma feature grande tem também um
  `ANDAMENTO.md`, com a situação geral e o ponto de partida para retomar em outro chat.
- **Tarefas:** um arquivo por tarefa, `Txx-<slug>.md`, numerado a partir de `T01` na ordem de dependência (quem
  bloqueia vem primeiro). Ficam ao lado do `README.md` ou numa subpasta `tarefas/`. Nunca um arquivo único com todas.
- **Situação** numa linha no topo de cada tarefa: `pronta`, `em andamento` ou `✅ feita (dd/mm/aaaa)`. `pronta`
  equivale ao `ready-for-agent` das skills.
- Escrito em português do Brasil.
- Specs e tarefas são **apagadas** quando a feature é implementada e aplicada (confirmar antes de apagar).

## Modelo de tarefa

```md
# Txx — <Título>

**Situação:** pronta
**Depende de:** Txx, Txx (ou "nada, pode começar já")

**Objetivo:** o comportamento ponta a ponta que a tarefa faz funcionar, do ponto de vista de quem usa, não uma lista
por camada.

## Escopo
- ...

## Fora do escopo
- ...

## Critério de pronto
- [ ] ...
- [ ] CR feito

## Resultado (dd/mm/aaaa)
Preenchido ao terminar: o que foi feito, onde, e o que o CR corrigiu.
```

## Quando uma skill diz "publicar no issue tracker"

- **Spec:** escrever ou atualizar o `README.md` da pasta da feature.
- **Tarefas:** criar os `Txx-<slug>.md` na pasta da feature e acrescentar a lista no `README.md` (ou no `ANDAMENTO.md`).

## Quando uma skill diz "buscar a tarefa"

Ler o arquivo indicado. Normalmente o usuário passa o caminho ou o número (`T03`) junto com a feature.
