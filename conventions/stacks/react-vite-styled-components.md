# Stack: React + Vite + styled-components

Convenções para SPAs React sem Next.js, derivadas do padrão [Next.js](nextjs-styled-components.md). Complementam as [convenções core](../core.md).

## Stack base

- React 18+ + [Vite](https://vitejs.dev/) (SPA)
- **JavaScript** (sem TypeScript) — arquivos `.jsx`/`.js`
- styled-components 6+ com tema customizado
- [react-router](https://reactrouter.com/) para rotas
- Sem biblioteca de gerenciamento de estado: hooks + contexts pequenos
- Node.js >= 20 e Yarn

## Estrutura

```
src/
├── main.jsx        # entry: monta o React, o router e os providers globais
├── pages/          # um componente por rota do react-router
├── components/     # um diretório por componente: <Nome>/index.jsx + styles.js
├── contexts/       # contexts React (tema, locale, ...)
├── hooks/          # hooks customizados (use<Coisa>.js)
├── locales/        # traduções: en.js, pt.js, index.js
└── styles/         # tema centralizado e estilos globais
```

## Componentes

Mesmo padrão do Next, em JavaScript:

```
src/components/<Nome>/
├── index.jsx    # o componente
└── styles.js    # styled-components do componente
```

- Estilos importados com namespace: `import * as S from './styles'` e usados como `<S.Footer>`, `<S.Link>`.
- Componentes exportados como `export default function <Nome>()`.
- Sem `'use client'` — não existe server component fora do Next.
- Imports absolutos a partir de `src/`, configurados no `vite.config.js` (`resolve.alias`).

## Hooks e contexts

- Lógica de domínio vive em hooks nomeados `use<Coisa>.js` em `src/hooks/`.
- Contexts só para estado realmente global e transversal (tema, locale), em `src/contexts/`, nomeados `<Coisa>Context.jsx`.

## Tema centralizado (`src/styles/`)

Nenhuma cor ou token hardcoded em componente — tudo vem do tema:

```
src/styles/
├── theme.js         # tokens base (cores nomeadas)
├── buildTheme.js    # monta o tema final (modo claro/escuro + preset de cor), quando houver
├── colorPresets.js  # presets de cor de destaque, quando houver
└── global.js        # estilos globais (createGlobalStyle)
```

Sem TypeScript não há `styled.d.ts`; o contrato do tema é o próprio `theme.js`.

## Internacionalização (`src/locales/`)

Mesmo padrão do Next, sem a verificação do compilador:

```
src/locales/
├── en.js       # fonte da verdade das chaves
├── pt.js       # espelha as chaves do en.js — paridade mantida por disciplina manual
└── index.js    # agrega os idiomas
```

Sem TypeScript, chave faltando não é acusada em build: ao mexer em `en.js`, atualize `pt.js` na mesma mudança. Strings de UI sempre via `useLocale()` — nunca hardcoded no componente.
