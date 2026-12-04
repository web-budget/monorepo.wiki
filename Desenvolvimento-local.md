# Desenvolvimento local

Como rodar e testar o webBudget para mexer no código. A organização do código está em [[Arquitetura]].

## Pré-requisitos

- **JDK 25**. O Gradle vem pelo wrapper (`gradlew`; no Windows, `gradlew.bat`).
- **Docker ligado**: o server sobe o PostgreSQL e o MailDev por ele, e a compilação e os testes usam o Testcontainers.
- **Node 24.15** ou mais novo e o **pnpm** da versão fixada em `client/package.json` (campo `packageManager`; o `corepack enable` cuida disso).

## Subir

Em `server/`:

```bash
./gradlew bootRun
```

O server sobe na porta **8085** com o perfil `dev` (sem TOTP) e sobe sozinho, pelo `server/compose.yaml`, o PostgreSQL (`localhost:5433`, banco, usuário e senha `webbudget`/`sa_webbudget`/`sa_webbudget`) e o MailDev, que captura os e-mails sem entregá-los (caixa de entrada em http://localhost:1080). Para o server usar o MailDev, salve em Configurações → E-mail o servidor `localhost`, porta `1025`, sem segurança e sem usuário, e ligue o envio.

Em `client/`:

```bash
pnpm install
pnpm dev
```

O Vite sobe em http://localhost:8086 e encaminha `/private` para o server. Entre com o administrador ([[Primeiro acesso]]); para escolher a senha, suba o server com `ADMIN_DEFAULT_PASSWORD=...` na primeira vez (o banco de desenvolvimento persiste entre as subidas).

## Comandos

| Server (`server/`) | |
|---|---|
| `./gradlew build` | gera o jOOQ, compila, testa e confere a cobertura |
| `./gradlew test --tests "*NomeDoTeste"` | uma classe de teste |
| `./gradlew koverHtmlReport` | relatório de cobertura em `build/reports/kover/html/` |

| Client (`client/`) | |
|---|---|
| `pnpm lint` | oxlint e ESLint, com correção automática |
| `pnpm build` | confere os tipos e gera o `dist/` |
| `pnpm test:coverage` | testes com cobertura, em `coverage/` |
| `pnpm exec prettier --write <arquivos>` | formata só o que você tocou |

## O que o CI confere

Todo PR roda, para a camada que mudou, o mesmo que você roda localmente:

- **Server:** `./gradlew koverXmlReport koverVerify`, que falha abaixo de **99% de linhas, 99% de instruções e 92% de ramos**.
- **Client:** `pnpm lint`, `pnpm build` e `pnpm test:coverage`, que falha abaixo de **100%**.

Os pisos de cobertura só sobem. Os testes do server rodam contra um PostgreSQL real e não usam mocks; os do client ficam ao lado do código, em `*.test.ts`.

## Banco de dados

Toda mudança de schema é um **changelog novo** do Liquibase em `server/src/main/resources/db/changelog/changes/<ano>/<mês>/`, incluído no fim do `db.changelog-master.xml`, com o seu `<rollback>`. Nunca edite um changelog já integrado: o Liquibase guarda o checksum e a subida quebra. As classes do jOOQ são regeneradas na compilação seguinte.

## Parar

Se a porta 8085 continuar ocupada depois de parar o Gradle, encerre o processo `java`. Se os containers `webbudget-postgres` e `webbudget-maildev` ficarem de pé, rode `docker compose down` em `server/`.
