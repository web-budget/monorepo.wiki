# Lançamentos

Como as versões do webBudget são nomeadas e quando saem.

## Versões

A versão atual é a **v4**, lançada no `v4.0.0`. Cada versão corresponde a um [milestone](https://github.com/web-budget/monorepo/milestones) do repositório e segue o formato `vX.Y.Z`. Antes do lançamento, a v4 passou por alphas (`v4.0.0-alphaN`) e por release candidates (`v4.0.0-rcN`). Toda issue entra num milestone, exceto spikes e itens de backlog, que ganham o milestone quando são agendados. O andamento fica no [Project do webBudget](https://github.com/orgs/web-budget/projects/7).

A v3 continua no repositório [arthurgregorio/web-budget](https://github.com/arthurgregorio/web-budget), separada deste.

## Releases e pré-lançamentos

**Cada milestone fechado gera uma tag e uma release do GitHub com o nome do milestone.** Uma versão nova pode passar antes por pré-lançamentos (`vX.Y.Z-rcN`), para teste, em que recursos ainda podem mudar:

| Versão | Release | `latest` | [[Demonstração|Demonstracao]] |
|---|---|---|---|
| `vX.Y.Z` | release normal | passa a apontar para ela | é atualizada |
| `vX.Y.Z-rcN` | publicada como **prerelease** | não é movida | não muda |

Quem quer a última versão lançada usa a `latest`; quem quer escolher quando atualizar fixa a tag no `.env` (`WEBBUDGET_VERSION=v4.0.0`) e faz um backup antes de trocá-la: veja [[Instalação com Docker|Instalacao com Docker]]. Os milestones `alpha` da v4 só organizaram o trabalho e não geraram tag, release nem imagem.

## As imagens

Publicar uma release dispara o workflow **Release** (veja [[Pipeline de CI]]), que constrói e envia duas imagens para o GitHub Container Registry:

- `ghcr.io/web-budget/server`
- `ghcr.io/web-budget/client`

Cada uma recebe a tag da release (`v4.0.0`) e, fora de prerelease, a `latest`. Uma release normal também redeploya a [[demonstração|Demonstracao]] pelo workflow **Deploy to Railway**. O número do `server/build.gradle.kts` (`0.0.1-SNAPSHOT`) e o do `client/package.json` (`0.0.0`) **não acompanham o milestone**: quem mostra a versão na interface é o `VITE_APP_VERSION`, que o workflow informa na construção do client com a tag da release. Sem ele (numa compilação local), o menu lateral mostra `dev`.

Para rodar código que ainda não saiu numa release, veja [[Compilar a partir do código-fonte|Compilar do codigo fonte]].

## Acompanhe

- [Milestones](https://github.com/web-budget/monorepo/milestones): o que entra em cada versão.
- [Releases](https://github.com/web-budget/monorepo/releases): as versões publicadas.
- [Issues](https://github.com/web-budget/monorepo/issues): o trabalho de cada uma.
- [Project do webBudget](https://github.com/orgs/web-budget/projects/7): o andamento por tarefa.

Para contribuir, veja [[Contribuindo]].
