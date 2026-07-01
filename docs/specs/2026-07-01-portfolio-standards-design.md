# Design: portfolio-standards — padrão de estrutura para projetos do portfólio

**Data:** 2026-07-01
**Status:** Design aprovado. Próximo passo: plano de implementação (skill `superpowers:writing-plans`).
**Origem:** Sessão de brainstorming no repositório `tomatracker` (`~/Code/tomatracker`), que serve de projeto de referência.

## Contexto e objetivo

Bruno quer padronizar a estrutura dos projetos do seu portfólio pessoal para que o padrão seja facilmente replicável. Foram avaliadas três estratégias — skill do Claude Code, arquivo Markdown de convenções, e boilerplate — e a decisão foi um **híbrido: repositório público de convenções (Markdown) + skill fina do Claude Code que aplica essas convenções**.

## Decisões tomadas (com justificativa)

1. **Stack pode variar entre projetos** (Next.js, APIs, CLIs, etc.). Por isso o boilerplate foi descartado como estratégia principal: ele só faz sentido com stack fixa. As convenções têm um núcleo universal + seções por stack.
2. **O padrão precisa funcionar com e sem Claude Code.** Por isso a fonte da verdade é um documento Markdown público e legível por qualquer pessoa; a skill apenas o aplica automaticamente.
3. **Escopo do padrão:** estrutura de pastas, padrões de código e documentação/vitrine. **Tooling e configs (ESLint, Prettier, tsconfig etc.) ficam de fora** — decisão explícita do Bruno.
4. **A skill mora dentro do próprio repositório** e é instalada via symlink em `~/.claude/skills/`. Tudo versionado num lugar só; o repo também mostra publicamente como o fluxo com IA é automatizado (isso em si é vitrine).
5. **A skill lê as convenções do clone local** (caminho fixo `~/Code/portfolio-standards`), não de URL do GitHub — funciona offline e é mais rápido. Limitação aceita: exige o repo clonado na máquina.

## Estrutura do repositório

```
portfolio-standards/
├── README.md                    # vitrine: o que é o padrão, como aplicar
├── conventions/
│   ├── core.md                  # universal: nomenclatura descritiva, componentização,
│   │                            #   commits, critérios de "pronto para portfólio"
│   ├── project-structure.md     # estrutura de pastas por tipo de projeto
│   └── stacks/
│       └── nextjs-styled-components.md   # extraído do tomatracker
├── templates/
│   └── README-template.md       # formato de README dos projetos (seções, screenshots)
└── skill/
    └── SKILL.md                 # a skill do Claude Code
```

## A skill

- **Nome:** `portfolio-project`.
- **Instalação:** symlink `~/.claude/skills/portfolio-project` → `~/Code/portfolio-standards/skill`. Atualizou o repo, a skill atualiza junto.
- **Fina por design:** não repete regras. Instrui o Claude a ler `conventions/core.md` + a seção da stack em uso e aplicar. Um único lugar para manter.
- **Gatilhos:** "criar novo projeto do portfólio", "adequar este projeto ao padrão do portfólio".
- **Dois modos:**
  - **Criar do zero:** monta a estrutura de pastas e o README no formato do template.
  - **Auditar/adequar:** compara um projeto existente com as convenções e ajusta.

## Conteúdo inicial das convenções (extraído do tomatracker)

O tomatracker (`~/Code/tomatracker`) é a referência concreta. Next.js 15 (App Router) + TypeScript + styled-components, PWA.

- **Estrutura:** `src/app`, `src/components/<Nome>/index.tsx + styles.ts`, `src/hooks`, `src/contexts`, `src/locales` (i18n próprio, `en.ts`/`pt.ts`), `src/styles` (tema centralizado: `theme.ts`, `buildTheme.ts`, `colorPresets.ts`, `global.ts`, `styled.d.ts`).
- **Padrões de código:** nomes descritivos sempre — nunca variáveis abreviadas ou de uma letra (exceção: `e` para eventos); tema centralizado; i18n desde o início; componentes com responsabilidade única.
- **Vitrine:** template de README baseado no `README.md` do tomatracker, com seções fixas (o que é, screenshot, stack, como rodar, deploy).

## Fluxo de uso

- **Com Claude:** "crie um projeto do portfólio chamado X usando Next.js" → skill dispara, monta tudo no padrão.
- **Sem Claude:** qualquer pessoa lê o repo público e replica manualmente.

## Fora de escopo (YAGNI)

- Boilerplate/template executável (ex.: `create-*`). Pode surgir depois como complemento da seção Next.js, não como estratégia.
- Padronização de tooling/configs.
- Automação de deploy ou CI.

## Próximos passos na nova sessão

1. Revisar este spec.
2. Invocar a skill `superpowers:writing-plans` para gerar o plano de implementação.
3. Implementar: convenções (core → stack Next.js), template de README, skill, symlink, README do repo.
