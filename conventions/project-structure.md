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
