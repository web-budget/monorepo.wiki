# Contribuindo

Esta página é um resumo. As regras que valem estão no repositório:

- [`CLAUDE.md`](https://github.com/web-budget/monorepo/blob/main/CLAUDE.md): issues, branches, pull requests, idioma e comentários, para o repositório inteiro;
- [`server/CLAUDE.md`](https://github.com/web-budget/monorepo/blob/main/server/CLAUDE.md): comandos, convenções de Kotlin, migrations e arquitetura do server;
- [`client/CLAUDE.md`](https://github.com/web-budget/monorepo/blob/main/client/CLAUDE.md): comandos, testes, estilos e arquitetura do client.

Se esta página e esses arquivos divergirem, os arquivos valem. A documentação para pessoas, como esta, fica na wiki, e não em arquivos `.md` do repositório.

## Idioma

Conversa, issues, PRs, mensagens de commit e os arquivos `CLAUDE.md` são em **português**. **Só o código e os identificadores são em inglês.**

## Toda mudança começa numa issue

Nenhum trabalho acontece sem uma [issue](https://github.com/web-budget/monorepo/issues), nem um erro de digitação. O corpo da issue é a especificação, e o que se aprende depois entra como comentário. Planos e specs de design nunca são commitados como arquivos.

O trabalho tem três níveis, e o **tipo** da issue diz o nível:

- **Épico** (`Epic`): o objetivo e a sequência das tarefas. Não tem branch nem PR.
- **Tarefa** (`Task`): agrupa o server e o client de uma entrega, sob um épico. Tem uma branch de longa duração, `feature/<N>-<slug>`, onde as subtarefas se integram.
- **Subtarefa** (`Feature`, `Maintenance` ou `Bug`): um pedaço de uma camada só (server, client ou infra e docs), com o próprio PR **contra a branch da tarefa**, nunca contra a `main`.

As ligações entre as issues usam os recursos nativos do GitHub (sub-issues e "bloqueada por"), e uma dependência entre tarefas aponta para a tarefa, nunca para uma subtarefa dela. Toda issue nasce com tipo, milestone (exceto spikes e itens de backlog), assignee e um item no [Project do webBudget](https://github.com/orgs/web-budget/projects/7), com Status, Size, Camada e Prioridade preenchidos. Uma tarefa que ainda não tem as regras decididas ganha o label `spec required` e só ganha subtarefas depois de a especificação ser decidida e escrita no corpo. Trabalho com telas novas ganha o label `design required` e passa por uma rodada de design antes do código. Com os dois labels, a ordem é especificação, design e subtarefas.

O corpo de uma subtarefa segue o modelo Motivação, Dependências (opcional), Design, Fora de escopo e Critérios de aceite, detalhado o bastante para alguém implementar só por ele. Bugs e manutenção pequena usam Problema, Correção e, se preciso, Por quê.

## Uma issue, um pull request

Um PR implementa exatamente uma issue e traz `Closes #N`, o **mesmo milestone** da issue e o assignee. Server, client e docs ou infra não dividem PR. Como o GitHub só honra o `Closes` quando o PR mira a branch padrão, o PR de uma subtarefa é vinculado à issue com uma chamada explícita do `gh`. Os PRs das subtarefas formam uma [stack nativa do GitHub](https://docs.github.com/en/pull-requests/how-tos/stacked-pull-requests) (extensão `gh stack`) cuja base é a branch da tarefa, nunca a `main`. O merge do PR do topo leva todos os de baixo. O PR da tarefa para a `main` fecha a tarefa e todas as suas subtarefas, e só é aberto quando o responsável pelo projeto o pede, depois de validar o trabalho na branch da tarefa.

## Branches e commits

Branches se chamam `feature/<N>-<slug>` ou `fix/<N>-<slug>` e começam pelo número da issue. Manutenção e documentação usam `fix/`.

As mensagens de commit são em português, no formato `<tipo>(<camada>): <resumo>`, por exemplo `feat(client): adiciona o filtro de período`, e referenciam a issue com `Refs #N`. Um commit toca uma camada só (`server`, `client`, `infra` ou `docs`); a exceção é o merge da `main` na branch da tarefa, `chore(merge): mescla a main na feature/<N>-<slug>`.

## Código

- **Sem comentários.** Se o código precisa de um comentário para ser entendido, renomeie ou reestruture. A única exceção é um porquê não óbvio que o código não consegue expressar, como o contorno de um bug de uma dependência.
- **Sem nomes abreviados**, nos dois lados: `wallet`, não `w`; `quantity`, não `qty`.
- **Server:** convenções oficiais do Kotlin, controllers devolvem `ResponseEntity<T>`, toda mudança de schema é um **changelog novo** do Liquibase (nunca se edita um já integrado), regras de negócio são validadores e os pisos de cobertura só sobem.
- **Client:** Composition API com `<script setup>` e TypeScript, testes `*.test.ts` ao lado do código, textos sempre pelo i18n (a mesma chave nos dois idiomas), cores pelos tokens do tema e o Prettier só nos arquivos que você tocou.

## Antes de abrir um PR

Rode as verificações da camada que mudou ([[Desenvolvimento local]]); o CI roda as mesmas ([[Pipeline de CI]]). Atualize o `CLAUDE.md` da camada quando o PR mudar algo descrito nele.
