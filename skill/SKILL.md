---
name: portfolio-project
description: Use when creating a new portfolio project for Bruno or adapting an existing project to the portfolio standard — triggers on "criar novo projeto do portfólio", "adequar este projeto ao padrão do portfólio" and equivalents.
---

# Portfolio Project

Aplica o padrão de projetos do portfólio do Bruno, definido em `~/Code/portfolio-standards`.

## Antes de qualquer coisa

Leia, nesta ordem (do clone local — funciona offline):

1. `~/Code/portfolio-standards/conventions/core.md`
2. `~/Code/portfolio-standards/conventions/project-structure.md`
3. A seção da stack em uso em `~/Code/portfolio-standards/conventions/stacks/` (ex.: `nextjs-styled-components.md`). Se não existir arquivo para a stack do projeto, aplique só o core + estrutura e avise o Bruno que a stack ainda não tem convenção documentada.

Se `~/Code/portfolio-standards` não existir, pare e peça para clonar: `git clone https://github.com/brunolbahiense/portfolio-standards ~/Code/portfolio-standards`.

**Não repita regras aqui.** A fonte da verdade são os arquivos de convenções; este arquivo só diz quando e como usá-los.

## Modo 1 — Criar projeto do zero

Gatilho: "crie um projeto do portfólio chamado X", "novo projeto do portfólio".

1. Monte a estrutura de pastas conforme `project-structure.md` + a seção da stack.
2. Crie o `README.md` do projeto preenchendo `~/Code/portfolio-standards/templates/README-template.md` (em inglês).
3. Siga as convenções de código e commits do `core.md` em todo o trabalho subsequente no projeto.

## Modo 2 — Auditar/adequar projeto existente

Gatilho: "adequar este projeto ao padrão do portfólio", "auditar contra o padrão".

1. Compare o projeto atual com as convenções (estrutura, nomenclatura, componentização, i18n, README, critérios de "pronto para portfólio").
2. Apresente a lista de divergências ao Bruno **antes** de mudar qualquer coisa.
3. Com aprovação, ajuste item a item, com commits pequenos no padrão do `core.md`.

Se a intenção não se encaixar em nenhum dos dois modos, pergunte ao Bruno qual deles usar antes de avançar.
