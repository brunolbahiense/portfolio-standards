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
