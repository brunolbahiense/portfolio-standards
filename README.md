# portfolio-standards

O padrão de estrutura dos [projetos do meu portfólio](https://github.com/brunolbahiense): convenções em Markdown (fonte da verdade, legível por qualquer pessoa) + uma skill do Claude Code que as aplica automaticamente.

## O que tem aqui

```
conventions/
├── core.md                          # universal: nomenclatura, componentização, commits,
│                                    #   i18n, critérios de "pronto para portfólio"
├── project-structure.md             # estrutura de pastas por tipo de projeto
└── stacks/
    ├── nextjs-styled-components.md      # convenções da stack Next.js (do tomatracker)
    └── react-vite-styled-components.md  # convenções da stack React SPA (Vite, sem TS)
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
