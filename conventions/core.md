# Convenções core (valem para qualquer stack)

Estas regras se aplicam a todo projeto do portfólio, independente de linguagem ou framework. Convenções específicas de stack ficam em [`conventions/stacks/`](stacks/).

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
