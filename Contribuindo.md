# Contribuindo

Toda melhoria e toda correção chegam por pull request ligado a uma issue. Issues, PRs e mensagens de commit são em **português**; o código e os identificadores, em inglês.

## 1. Abra uma issue

Antes de escrever código, abra uma [issue](https://github.com/web-budget/monorepo/issues) (ou comente numa existente) dizendo o problema ou a melhoria e o que você pretende mudar. É ali que a proposta é discutida e aceita. Os mantenedores colocam as issues aceitas num [milestone](https://github.com/web-budget/monorepo/milestones), que é a versão em que a mudança vai sair.

## 2. Crie a branch

Faça um fork e crie a branch a partir da `main`, com o tipo e o número da issue:

- `feature/<N>-<descricao>` para funcionalidades;
- `fix/<N>-<descricao>` para correções, manutenção e documentação.

Por exemplo, `feature/123-filtro-por-carteira`.

## 3. Faça os commits

Mensagens no formato `<tipo>(<camada>): <resumo>`, no imperativo, com `Refs #<N>` no corpo:

```
feat(client): adiciona o filtro por carteira no extrato

Refs #123
```

Os tipos são `feat`, `fix`, `refactor`, `test`, `docs` e `chore`; a camada é `server`, `client`, `infra` ou `docs`. Um commit toca uma camada só.

## 4. Abra o pull request

- Contra a `main`, com `Closes #<N>` na descrição.
- Uma issue por PR, e uma camada por PR: uma mudança no server e no client vira duas issues, com um PR cada.
- O CI precisa passar: testes, lint, tipos e os pisos de cobertura ([[Desenvolvimento local]]).

## Convenções de código

As regras completas estão nos arquivos [`CLAUDE.md`](https://github.com/web-budget/monorepo/blob/main/CLAUDE.md), [`server/CLAUDE.md`](https://github.com/web-budget/monorepo/blob/main/server/CLAUDE.md) e [`client/CLAUDE.md`](https://github.com/web-budget/monorepo/blob/main/client/CLAUDE.md). As principais:

- Sem comentários no código: um nome melhor ou uma função a mais, no lugar.
- Sem nomes abreviados (`wallet`, não `w`).
- Toda regra de negócio do server é um validador.
- Todo texto do client passa pelo i18n, com a mesma chave em português e inglês.

## Versões

O projeto usa [versionamento semântico](https://semver.org/lang/pt-BR/) (`vX.Y.Z`). Cada milestone fechado vira uma tag e uma [release](https://github.com/web-budget/monorepo/releases), com as imagens Docker publicadas no `ghcr.io`. Uma versão pode ter antes pré-lançamentos (`vX.Y.Z-rcN`), que não movem a tag `latest`.
