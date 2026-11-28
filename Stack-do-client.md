# Stack do client

O `client/` é a interface web do webBudget. As versões vêm do `client/package.json`. A visão de conjunto está em [[Arquitetura]].

## Ferramentas

- **Node 24.15 ou mais novo** (campo `engines`) e **pnpm 12.21.0** (campo `packageManager`).
- **Vite 8** (porta de desenvolvimento 8086, com proxy de `/private` para o server na 8085) e **TypeScript 6.0**. O TypeScript fica na linha 6.0 de propósito: o 7 derruba o `vue-tsc`.
- Alias `@` para `src/`.

## Aplicação

- **Vue 3** com Composition API e `<script setup lang="ts">`.
- **Vue Router 5**, com um arquivo de rotas por seção (Dashboards, Financeiro, Cadastros, Configurações e as rotas públicas), páginas carregadas sob demanda e um guard que confere a sessão e a role de cada seção.
- **Pinia 4**, no estilo de composição, com um `reset()` por store para o fim da sessão.
- **axios**, usado só em `src/api/`, sempre na mesma origem (`/private/v1`). O interceptor converte toda falha em um `ApiError`.
- **vue-i18n 11**, com os catálogos `pt_BR.json` e `en_US.json` sempre com as mesmas chaves. O idioma vem do perfil da sessão, depois da escolha guardada no navegador, depois do navegador.
- **vee-validate** com **Zod 4** nos formulários.
- **Chart.js 4** com **vue-chartjs** nos gráficos dos dashboards.
- **vue-sonner** para avisos e **VueUse** para utilitários.

## Interface

- **shadcn-vue** (componentes em `components/ui/`, sobre **Reka UI**) e **Tailwind 4**, sem arquivo de configuração em JavaScript: os tokens de cor ficam em `src/assets/theme.css`, para o tema claro e o escuro.
- Estilo visual **Caderno verde**: IBM Plex Sans na interface e IBM Plex Mono nos valores, entregues pelo bundle (nada de fonte externa).
- Ícones **Lucide**, tema claro, escuro ou do sistema.

## Testes e qualidade

- **Vitest 5** com `jsdom` e **Vue Test Utils**; arquivos `*.test.ts` ao lado do código.
- Cobertura **v8 com piso de 100%** em instruções, ramos, funções e linhas, imposto pelo CI. Ficam fora da medição os componentes gerados do shadcn-vue, a camada `src/api/`, `src/types.ts` e `src/main.ts`.
- **oxlint** e **ESLint 10** no `pnpm lint`; **Prettier** com o estilo sem ponto e vírgula, aspas simples e 100 colunas.

## Convenções

Nomes completos, código sem comentários, componentes reutilizáveis em pastas por papel (`layout/`, `listing/`, `forms/` e outras) e toda tela de cadastro seguindo o mesmo desenho de lista, formulário e detalhe. A lista completa está no [`client/CLAUDE.md`](https://github.com/web-budget/monorepo/blob/main/client/CLAUDE.md). Para rodar e testar, veja [[Desenvolvimento local]].
