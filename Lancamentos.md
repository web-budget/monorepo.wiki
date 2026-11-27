# Lançamentos

Como as versões do webBudget são nomeadas e quando saem.

## Versões

A versão em desenvolvimento é a **v4**. Cada versão corresponde a um [milestone](https://github.com/web-budget/monorepo/milestones) do repositório. As versões `alpha` seguiram o formato `v4.0.0-alphaN` e o `v4.0.0-alpha3` foi a última. A partir do `v4.0.0-rc1` o formato é `v4.0.0-rcN` (`v4.0.0-rc1`, `v4.0.0-rc2`...) e, no fim, o `v4.0.0`. Toda issue entra num milestone, exceto spikes e itens de backlog, que ganham o milestone quando são agendados. O andamento fica no [Project do webBudget](https://github.com/orgs/web-budget/projects/7).

A última versão **estável** é a **v3**, no repositório [arthurgregorio/web-budget](https://github.com/arthurgregorio/web-budget), até o `v4.0.0` sair.

## Do RC à release

Os milestones `alpha` só organizaram o trabalho: não geraram tag, release nem imagem. A partir do `v4.0.0-rc1`, **cada milestone fechado gera uma tag e uma release do GitHub com o nome do milestone**:

| Versão | Release | `latest` |
|---|---|---|
| `v4.0.0-rc1`, `v4.0.0-rc2`... | publicada como **prerelease** | não é movida |
| `v4.0.0` | release normal | passa a apontar para ela |

Por isso a tag `latest` das imagens só existe a partir do `v4.0.0`. Quem instala um RC informa a tag dele no `.env` (`WEBBUDGET_VERSION=v4.0.0-rc1`): veja [[Instalação com Docker|Instalacao com Docker]].

## As imagens

Publicar uma release dispara o workflow **Release** (veja [[Pipeline de CI]]), que constrói e envia duas imagens para o GitHub Container Registry:

- `ghcr.io/web-budget/server`
- `ghcr.io/web-budget/client`

Cada uma recebe a tag da release (`v4.0.0-rc1`) e, fora de prerelease, a `latest`. O número do `server/build.gradle.kts` (`0.0.1-SNAPSHOT`) e o do `client/package.json` (`0.0.0`) **não acompanham o milestone**: quem mostra a versão na interface é o `VITE_APP_VERSION`, que o workflow informa na construção do client com a tag da release. Sem ele (numa compilação local), o menu lateral mostra `dev`.

Para rodar código que ainda não saiu numa release, veja [[Compilar a partir do código-fonte|Compilar do codigo fonte]].

## Acompanhe

- [Milestones](https://github.com/web-budget/monorepo/milestones): o que entra em cada versão.
- [Releases](https://github.com/web-budget/monorepo/releases): as versões publicadas.
- [Issues](https://github.com/web-budget/monorepo/issues): o trabalho de cada uma.
- [Project do webBudget](https://github.com/orgs/web-budget/projects/7): o andamento por tarefa.

Para contribuir, veja [[Contribuindo]].
