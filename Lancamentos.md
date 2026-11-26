# Lançamentos

Como as versões do webBudget são nomeadas e quando saem.

## Versões

A versão em desenvolvimento é a **v4**. Cada versão corresponde a um [milestone](https://github.com/web-budget/monorepo/milestones) do repositório, e as versões `alpha` seguem o formato `v4.0.0-alphaN` (`v4.0.0-alpha1`, `v4.0.0-alpha2`...). O `alpha1` e o `alpha2` já foram concluídos, e o trabalho em andamento está no milestone aberto (hoje o `alpha3`). Toda issue entra num milestone, exceto spikes e itens de backlog, que ganham o milestone quando são agendados. O andamento fica no [Project do webBudget](https://github.com/orgs/web-budget/projects/7).

A última versão **estável** é a **v3**, no repositório [arthurgregorio/web-budget](https://github.com/arthurgregorio/web-budget).

## As alphas não geram release

As versões `alpha` da v4 **não geram release do GitHub nem imagem Docker**. A v4 ainda está sendo portada da v3, e o que muda de um milestone para o outro é o código da `main`. Quem quiser experimentar uma alpha compila o código: veja [[Compilar a partir do código-fonte|Compilar do codigo fonte]].

Nesse modelo, a "versão" que alguém roda é um commit da `main` (ou o último de um milestone). O número do `server/build.gradle.kts` (`0.0.1-SNAPSHOT`) e o do `client/package.json` (`0.0.0`) **não acompanham o milestone**; quem mostra a versão na interface é o `VITE_APP_VERSION`, informado na compilação do client, e sem ele o menu lateral mostra `dev`.

## O workflow de release

O repositório já tem o workflow **Release** (veja [[Pipeline de CI]]), que roda quando uma release do GitHub é publicada ou à mão, informando a versão. Ele constrói o client com `VITE_APP_VERSION` igual à tag e guarda o `dist/` como artefato. Não publica imagens nem o server, e nenhuma release foi publicada até aqui.

## Acompanhe

- [Milestones](https://github.com/web-budget/monorepo/milestones): o que entra em cada versão.
- [Issues](https://github.com/web-budget/monorepo/issues): o trabalho de cada uma.
- [Project do webBudget](https://github.com/orgs/web-budget/projects/7): o andamento por tarefa.

Para contribuir, veja [[Contribuindo]].
