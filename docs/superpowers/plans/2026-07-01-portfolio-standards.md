# portfolio-standards — Plano de Implementação

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Criar o repositório de convenções do portfólio (Markdown como fonte da verdade) + skill fina do Claude Code que as aplica, conforme o spec aprovado em `docs/specs/2026-07-01-portfolio-standards-design.md`.

**Architecture:** Repositório só de documentação — sem código executável, sem testes automatizados. Cada task cria um arquivo Markdown completo e o commita. A verificação de cada task é ler o arquivo de volta e conferir contra um checklist concreto (não há suíte de testes; TDD não se aplica a conteúdo Markdown). A skill mora em `skill/` e é instalada via symlink em `~/.claude/skills/portfolio-project`.

**Tech Stack:** Markdown puro + skill do Claude Code (SKILL.md com frontmatter YAML).

**Decisão de idioma (tomada neste plano):** as convenções e o README do repo ficam em **português** (idioma do spec, do CLAUDE.md e dos commits do Bruno). O template de README de projeto fica em **inglês**, porque espelha o README do tomatracker (a vitrine de referência aprovada, escrita em inglês).

**Fonte concreta:** todo o conteúdo abaixo foi extraído do `~/Code/tomatracker` (estrutura `src/`, README, log de commits) em 2026-07-01.

---

### Task 1: `conventions/core.md` — convenções universais

**Files:**
- Create: `conventions/core.md`

- [ ] **Step 1: Criar o arquivo com este conteúdo exato**

````markdown
# Convenções core (valem para qualquer stack)

Estas regras se aplicam a todo projeto do portfólio, independente de linguagem ou framework. Convenções específicas de stack ficam em [`stacks/`](stacks/).

## Nomenclatura

- **Nomes descritivos sempre.** Nunca variáveis abreviadas ou de uma letra.
  - Exceção única: `e` para eventos (ex.: `onClick={(e) => ...}`).
  - ✅ `remainingSeconds`, `completedTasks`, `buildTheme`
  - ❌ `remSec`, `ct`, `bt`, `x`
- Funções nomeadas pelo que fazem (`downloadDailyReport`), booleanos como pergunta (`isMuted`, `hasCompletedTasks`).
- Arquivos e pastas seguem a convenção da stack (ver a seção da stack em uso).

## Componentização / responsabilidade única

- Cada unidade (componente, módulo, hook, função) tem **uma responsabilidade clara**.
- Se uma unidade faz duas coisas, divida. Prefira arquivos pequenos e focados a arquivos grandes que fazem demais.
- Lógica reutilizável sai da UI: em React, extraia para hooks; em outros contextos, para módulos próprios.

## Commits

- **Conventional Commits, mensagem em português**, descrevendo o resultado (não o processo):
  - `feat:` nova funcionalidade
  - `fix:` correção de bug
  - `docs:` só documentação
  - `chore:` manutenção (deps, limpeza, configs)
  - Exemplos reais: `feat: som confiável com AudioContext compartilhado e labels visíveis`, `fix: aumentar título do site no mobile (18px → 36px)`.
- Commits pequenos e frequentes; cada commit deixa o projeto num estado consistente.

## Internacionalização

- Projetos com interface de usuário nascem bilíngues: **inglês e português (pt-BR)**, com detecção automática do idioma do navegador quando aplicável.
- Nenhuma string de UI hardcoded no componente — sempre via camada de i18n.

## Critérios de "pronto para portfólio"

Um projeto só entra no portfólio quando:

1. **README no formato do template** ([`templates/README-template.md`](../templates/README-template.md)) — em inglês, com descrição, features, stack, como rodar e estrutura.
2. **Deploy público funcionando**, com o link no topo do README.
3. **Screenshot ou GIF** do app no README.
4. **Sem código morto nem TODOs** soltos no código.
5. **Repositório público** com histórico de commits legível (Conventional Commits).
````

- [ ] **Step 2: Verificar o arquivo**

Run: `grep -c '^## ' conventions/core.md`
Expected: `5` (Nomenclatura, Componentização, Commits, Internacionalização, Critérios)

- [ ] **Step 3: Commit**

```bash
git add conventions/core.md
git commit -m "feat: convenções core universais do padrão do portfólio"
```

---

### Task 2: `conventions/project-structure.md` — estrutura de pastas por tipo de projeto

**Files:**
- Create: `conventions/project-structure.md`

- [ ] **Step 1: Criar o arquivo com este conteúdo exato**

````markdown
# Estrutura de pastas por tipo de projeto

Todo projeto do portfólio, independente do tipo, tem na raiz:

```
<projeto>/
├── README.md        # no formato de templates/README-template.md
├── docs/            # specs e documentação de design (quando existirem)
└── src/             # todo o código-fonte vive aqui, nunca na raiz
```

## Web app (Next.js App Router)

Estrutura de referência (extraída do tomatracker). Detalhes de código em [`stacks/nextjs-styled-components.md`](stacks/nextjs-styled-components.md).

```
src/
├── app/            # rotas, layout raiz e registry do styled-components
├── components/     # um diretório por componente: <Nome>/index.tsx + styles.ts
├── contexts/       # contexts React (tema, locale, ...)
├── hooks/          # hooks customizados (use<Coisa>.ts)
├── locales/        # traduções: en.ts, pt.ts, index.ts
└── styles/         # tema centralizado e estilos globais
```

## Outros tipos (API, CLI, ...)

Ainda não há projeto de referência desses tipos no portfólio. Quando o primeiro surgir, a estrutura dele será documentada aqui (decisão YAGNI registrada no spec de design: não inventar estrutura sem caso real).
````

- [ ] **Step 2: Verificar o arquivo**

Run: `grep -c '^## ' conventions/project-structure.md`
Expected: `2`

- [ ] **Step 3: Commit**

```bash
git add conventions/project-structure.md
git commit -m "feat: estrutura de pastas por tipo de projeto"
```

---

### Task 3: `conventions/stacks/nextjs-styled-components.md` — convenções da stack Next.js

**Files:**
- Create: `conventions/stacks/nextjs-styled-components.md`

- [ ] **Step 1: Criar o arquivo com este conteúdo exato**

````markdown
# Stack: Next.js + TypeScript + styled-components

Convenções extraídas do [tomatracker](https://github.com/brunolbahiense/tomatracker), projeto de referência do portfólio. Complementam as [convenções core](../core.md).

## Stack base

- Next.js 15+ (App Router) + React 18+
- TypeScript em modo `strict`
- styled-components 6+ com tema customizado
- Sem biblioteca de gerenciamento de estado: hooks + contexts pequenos
- PWA quando fizer sentido (`@ducanh2912/next-pwa`)
- Node.js >= 20 e Yarn

## Componentes

Um diretório por componente, sempre com dois arquivos:

```
src/components/<Nome>/
├── index.tsx    # o componente
└── styles.ts    # styled-components do componente
```

- Estilos importados com namespace: `import * as S from './styles'` e usados como `<S.Footer>`, `<S.Link>`.
- Componentes exportados como `export default function <Nome>()`.
- `'use client'` no topo apenas dos componentes que precisam (interatividade, hooks).
- Imports absolutos a partir de `src/` (ex.: `import useLocale from 'hooks/useLocale'`), configurados no `tsconfig.json`.

Exemplo real (Footer do tomatracker):

```tsx
'use client'

import useLocale from 'hooks/useLocale'
import * as S from './styles'

export default function Footer() {
  const locale = useLocale()

  return (
    <S.Footer>
      <S.Name>
        {locale.footer.madeBy} <strong>{locale.footer.name}</strong>
      </S.Name>
    </S.Footer>
  )
}
```

## Hooks e contexts

- Lógica de domínio vive em hooks nomeados `use<Coisa>.ts` em `src/hooks/` (ex.: `usePomodoro`, `useTasks`, `useLocale`).
- Contexts só para estado realmente global e transversal (tema, locale), em `src/contexts/`, nomeados `<Coisa>Context.tsx`.

## Tema centralizado (`src/styles/`)

Nenhuma cor ou token hardcoded em componente — tudo vem do tema:

```
src/styles/
├── theme.ts         # tokens base (cores nomeadas)
├── buildTheme.ts    # monta o tema final (modo claro/escuro + preset de cor)
├── colorPresets.ts  # presets de cor de destaque
├── global.ts        # estilos globais (createGlobalStyle)
└── styled.d.ts      # tipagem do DefaultTheme do styled-components
```

## Internacionalização (`src/locales/`)

i18n próprio, sem biblioteca, desde o início do projeto:

```
src/locales/
├── en.ts       # fonte da verdade: define e exporta o type Translations
├── pt.ts       # tipado como Translations — o compilador acusa chave faltando
└── index.ts    # agrega os idiomas e expõe o type Locale
```

```ts
// index.ts
import en from './en'
import pt from './pt'

export type { Translations } from './en'

export const translations = { en, pt }
export type Locale = keyof typeof translations
```

Strings de UI sempre via `useLocale()` — nunca hardcoded no componente.
````

- [ ] **Step 2: Verificar o arquivo**

Run: `grep -c '^## ' conventions/stacks/nextjs-styled-components.md`
Expected: `5`

- [ ] **Step 3: Commit**

```bash
git add conventions/stacks/nextjs-styled-components.md
git commit -m "feat: convenções da stack Next.js + styled-components extraídas do tomatracker"
```

---

### Task 4: `templates/README-template.md` — template de README de projeto

**Files:**
- Create: `templates/README-template.md`

- [ ] **Step 1: Criar o arquivo com este conteúdo exato**

O template é em inglês (espelha o README do tomatracker). Placeholders entre `<...>` são preenchidos por projeto; comentários HTML orientam quem preenche.

````markdown
# <emoji> <Project Name>

<One-line tagline: what the project does for the user.>

**Live app:** [<project>.vercel.app](https://<project>.vercel.app/)

<!-- Screenshot or GIF of the app right here. -->

<Short paragraph (2-4 sentences) expanding the tagline: what it is, the core loop, what makes it worth using.>

## Features

- **<Feature name>** — <what it does and the detail that makes it good>
- **<Feature name>** — <...>
<!-- One bullet per user-facing feature. Lead with the bolded feature name. -->

## Tech stack

- [<Framework + version>](<link>)
- <Language / key libraries, one per line, with links>

<!-- Optional closing line about notable architecture choices,
     e.g. "No state management library — plain React hooks and two small contexts." -->

## Getting started

Requires <runtime + minimum version> and <package manager>.

```bash
git clone https://github.com/brunolbahiense/<project>.git
cd <project>
<install command>
<dev command>
```

Open [http://localhost:3000](http://localhost:3000).

| Script    | Description                  |
| --------- | ---------------------------- |
| `<dev>`   | Start the development server |
| `<build>` | Production build             |
| `<start>` | Serve the production build   |
| `<lint>`  | Run lint checks              |

## Project structure

```
src/
├── <folder>/     # <what lives here>
└── <folder>/     # <...>
```

## Author

Made by **Bruno Bahiense** — [GitHub](https://github.com/brunolbahiense) · [LinkedIn](https://www.linkedin.com/in/brunolbahiense/)
````

- [ ] **Step 2: Verificar o arquivo**

Run: `grep -c '^## ' templates/README-template.md`
Expected: `5` (Features, Tech stack, Getting started, Project structure, Author)

- [ ] **Step 3: Commit**

```bash
git add templates/README-template.md
git commit -m "feat: template de README de projeto baseado no tomatracker"
```

---

### Task 5: `skill/SKILL.md` — a skill do Claude Code

**Files:**
- Create: `skill/SKILL.md`

- [ ] **Step 1: Criar o arquivo com este conteúdo exato**

A skill é fina por design: não repete regras, só aponta para as convenções e diz como aplicá-las.

````markdown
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
````

- [ ] **Step 2: Verificar frontmatter da skill**

Run: `head -4 skill/SKILL.md`
Expected: `---`, `name: portfolio-project`, linha `description: ...`, `---`

- [ ] **Step 3: Commit**

```bash
git add skill/SKILL.md
git commit -m "feat: skill portfolio-project que aplica as convenções"
```

---

### Task 6: Instalar a skill via symlink

**Files:**
- Create (fora do repo): symlink `~/.claude/skills/portfolio-project` → `~/Code/portfolio-standards/skill`

- [ ] **Step 1: Criar o symlink**

```bash
mkdir -p ~/.claude/skills
ln -sfn ~/Code/portfolio-standards/skill ~/.claude/skills/portfolio-project
```

- [ ] **Step 2: Verificar que o symlink resolve para o SKILL.md**

Run: `readlink ~/.claude/skills/portfolio-project && cat ~/.claude/skills/portfolio-project/SKILL.md | head -3`
Expected: o caminho `/Users/brunoluisbahiense/Code/portfolio-standards/skill` e o início do frontmatter (`---`, `name: portfolio-project`)

- [ ] **Step 3: Nada a commitar** (o symlink vive fora do repo; a instrução de instalação entra no README na Task 7)

---

### Task 7: `README.md` do repositório

**Files:**
- Create: `README.md`

- [ ] **Step 1: Criar o arquivo com este conteúdo exato**

````markdown
# portfolio-standards

O padrão de estrutura dos [projetos do meu portfólio](https://github.com/brunolbahiense): convenções em Markdown (fonte da verdade, legível por qualquer pessoa) + uma skill do Claude Code que as aplica automaticamente.

## O que tem aqui

```
conventions/
├── core.md                          # universal: nomenclatura, componentização, commits,
│                                    #   i18n, critérios de "pronto para portfólio"
├── project-structure.md             # estrutura de pastas por tipo de projeto
└── stacks/
    └── nextjs-styled-components.md  # convenções da stack Next.js (do tomatracker)
templates/
└── README-template.md               # formato de README dos projetos
skill/
└── SKILL.md                         # skill "portfolio-project" do Claude Code
```

## Como usar

### Sem Claude Code

Leia [`conventions/core.md`](conventions/core.md), a [estrutura de pastas](conventions/project-structure.md) e a seção da sua stack em [`conventions/stacks/`](conventions/stacks/), e aplique manualmente. O README do projeto segue [`templates/README-template.md`](templates/README-template.md).

### Com Claude Code

Instale a skill uma vez (exige este repo clonado em `~/Code/portfolio-standards`):

```bash
git clone https://github.com/brunolbahiense/portfolio-standards ~/Code/portfolio-standards
mkdir -p ~/.claude/skills
ln -sfn ~/Code/portfolio-standards/skill ~/.claude/skills/portfolio-project
```

Depois, em qualquer sessão:

- **"crie um projeto do portfólio chamado X usando Next.js"** → monta a estrutura e o README no padrão.
- **"adequar este projeto ao padrão do portfólio"** → audita o projeto contra as convenções e propõe os ajustes.

Como a skill lê as convenções do clone local, um `git pull` aqui atualiza a skill junto — nada para reinstalar.

## Projeto de referência

As convenções foram extraídas do [tomatracker](https://github.com/brunolbahiense/tomatracker) (Next.js 15 + TypeScript + styled-components, PWA). O design deste repositório está documentado em [`docs/specs/2026-07-01-portfolio-standards-design.md`](docs/specs/2026-07-01-portfolio-standards-design.md).
````

- [ ] **Step 2: Verificar links relativos do README**

Run: `ls conventions/core.md conventions/project-structure.md conventions/stacks/nextjs-styled-components.md templates/README-template.md skill/SKILL.md docs/specs/2026-07-01-portfolio-standards-design.md`
Expected: os 6 caminhos listados, sem erro (todos os links relativos do README existem)

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: README do repositório com instruções de uso e instalação da skill"
```

---

## Verificação final (após todas as tasks)

- [ ] `git log --oneline` mostra um commit por task (6 commits novos), todos em Conventional Commits pt-BR.
- [ ] `find conventions templates skill -type f` lista exatamente os 5 arquivos da estrutura do spec.
- [ ] Numa sessão nova do Claude Code, a skill `portfolio-project` aparece na lista de skills disponíveis (valida o symlink de ponta a ponta).
