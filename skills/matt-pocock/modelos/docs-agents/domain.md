# Domain docs

Como as skills de engenharia leem a documentação de domínio deste repo. **Substitui o padrão das skills** (glossário e
ADRs na raiz): aqui cada feature tem o seu.

## Layout: um contexto por feature, dentro de `docs/`

```
docs/
├── <feature>/
│   ├── README.md          ← spec
│   ├── GLOSSARY.md        ← termos da feature
│   └── adr/               ← decisões da feature
└── <outra-feature>/
    ├── GLOSSARY.md
    └── adr/
```

- Não há `GLOSSARY.md` nem `docs/adr/` na raiz.
- Glossário e ADRs são criados **só quando há algo para escrever** (pela `domain-modeling`, via `/grill-with-docs`),
  sempre na pasta da feature em discussão.

## Antes de explorar, leia

- O `GLOSSARY.md` da pasta da feature em que vai trabalhar, se existir.
- As ADRs em `docs/<feature>/adr/` que tocam a área.

Se não existirem, **siga em silêncio**: não aponte a ausência nem sugira criar de antemão.

## Use o vocabulário do glossário

Ao nomear um conceito do domínio (título de tarefa, proposta, hipótese, nome de teste), use o termo do glossário. Não
troque por sinônimos que ele manda evitar. Se o conceito não está lá, ou você está inventando linguagem que o projeto
não usa (reconsidere) ou há uma lacuna real (anote para a `domain-modeling`).

## Aponte conflitos com ADRs

Se a saída contradiz uma ADR existente, diga isso explicitamente em vez de passar por cima:

> _Contradiz a ADR-0002 (…), mas vale reabrir porque…_
