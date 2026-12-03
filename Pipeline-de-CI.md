# Pipeline de CI

Quatro workflows do GitHub Actions ficam em `.github/workflows/`, mais o Dependabot. Dois conferem o código, um publica as imagens numa release e um redeploya a demo ([[Lançamentos|Lancamentos]]).

| Workflow | Roda em | O que faz |
|---|---|---|
| `ci.yml`, **CI** | todo pull request e todo push na `main` | testa o server e/ou o client, conforme o que mudou |
| `codeql.yml`, **CodeQL** | pushes e PRs na `main`, e toda segunda-feira às 03:30 UTC | análise de código do GitHub |
| `release.yml`, **Release** | uma release publicada | constrói e envia as imagens do server e do client para o `ghcr.io` |
| `release-railway.yml`, **Deploy to Railway** | o `Release` concluído com sucesso, ou execução manual | redeploya a demo no Railway (https://demo.webbudget.com.br) quando a release não é prerelease |

## CI

Um primeiro job, **Detect changed layers**, usa o `dorny/paths-filter` para decidir o que rodar: mudanças em `server/` ou em `sample-data/` (que o `DemoDataTest` do server carrega) rodam o job do server, mudanças em `client/` rodam o do client, e mudar o próprio `ci.yml` roda os dois. Um PR só de documentação não roda nenhum. Uma nova execução no mesmo PR cancela a anterior.

**Test server** (JDK 25 Liberica e Gradle):

```bash
./gradlew koverXmlReport koverVerify
```

Roda a suíte inteira (o Testcontainers sobe o PostgreSQL, que o jOOQ e os testes de integração exigem) e falha se a cobertura ficar abaixo dos pisos de `server/build.gradle.kts`: **99% de linhas, 99% de instruções e 92% de ramos**.

**Test client** (Node 24 e pnpm pelo campo `packageManager`), nesta ordem:

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm build
pnpm test:coverage
```

O `pnpm build` confere os tipos e gera o `dist/`, e o `pnpm test:coverage` falha se algum dos quatro pisos de cobertura ficar abaixo de **100%**. O CI não confere o Prettier.

## CodeQL

Analisa o Kotlin/Java e o JavaScript/TypeScript, com o mesmo filtro de camadas do CI: um PR ou push analisa só o que tocou, e a execução semanal analisa as duas. A análise do `java-kotlin` gera as classes do jOOQ (`jooqCodegen`) e compila o server (`testClasses`) antes de analisar. Os achados aparecem em **Security → Code scanning**.

## Release

O workflow **Release** roda quando uma release do GitHub é publicada (só esse gatilho: não há execução manual, porque um disparo manual não diria se é prerelease e enviaria a `latest`). Ele tem permissão `packages: write`, entra no `ghcr.io` com o `GITHUB_TOKEN` e tem dois jobs, que as releases normais e os pré-lançamentos (`vX.Y.Z-rcN`) percorrem do mesmo jeito ([[Lançamentos|Lancamentos]]):

- **Publish server image**: com JDK 25 e Gradle, roda `./gradlew bootBuildImage --imageName=ghcr.io/web-budget/server:<tag>` em `server/` (imagem por Cloud Native Buildpacks, sem Dockerfile) e envia a tag da release.
- **Publish client image**: constrói o `client/Dockerfile` com `VITE_APP_VERSION` igual à tag e envia `ghcr.io/web-budget/client:<tag>`.

A tag da release vai sempre. A `latest` só é enviada quando a release **não** é prerelease: os pré-lançamentos não a movem. Os pacotes `server` e `client` ficam ligados ao repositório pela label `org.opencontainers.image.source` das imagens, e ficar públicos é uma configuração da organização. Veja [[Instalação com Docker|Instalacao com Docker]] para usar as imagens.

## Deploy to Railway

O workflow **Deploy to Railway** mantém a demo em https://demo.webbudget.com.br em dia com as releases ([[Demonstração|Demonstracao]]). Roda quando o workflow **Release** termina com sucesso para uma release publicada deste repositório, e também por **Run workflow** (`workflow_dispatch`), para o primeiro deploy e para um redeploy manual. A permissão do workflow é só `contents: read`, e os jobs de deploy não têm nenhuma. Duas execuções nunca rodam ao mesmo tempo: a segunda espera a primeira.

- **Check release**: lê com `gh release view` se a release é prerelease. Numa prerelease os deploys não rodam, então os pré-lançamentos não tocam a demo. Na execução manual a checagem é pulada.
- **Deploy server**: `railway redeploy --service webbudget-server --environment production --from-source`, que puxa a imagem `latest` nova do `ghcr.io`, e espera um deployment mais novo que o anterior chegar a `SUCCESS` (até 60 tentativas de 10 segundos; `FAILED`, `CRASHED`, `REMOVED` ou `SKIPPED` falham o job).
- **Deploy client**: depois do server, o mesmo redeploy para o `webbudget-client`, sem esperar o deployment terminar.

Os dois jobs de deploy rodam no container do CLI do Railway, fixado por digest, com o segredo `RAILWAY_TOKEN` (um token de projeto do Railway).

Os serviços do Railway, o domínio, o segredo e o login com Google são configurados à mão, uma vez ([[Perfis do Spring]] traz o perfil `railway` que o server usa lá).

## Dependabot

Toda semana, o Dependabot abre PRs de atualização para o Gradle (`/server`), o npm (`/client`) e as próprias actions.

## Reproduzindo o CI localmente

Rode os mesmos comandos a partir de `server/` e `client/` ([[Desenvolvimento local]]). O Docker precisa estar ligado para a suíte do server.
