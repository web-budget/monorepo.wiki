# Desenvolvimento local

Como rodar, testar e medir o webBudget na sua máquina para mexer no código. Para só experimentar uma versão compilada, veja [[Compilar a partir do código-fonte|Compilar do codigo fonte]].

## Pré-requisitos

- **JDK 25**
- **Docker ligado**: o `bootRun` sobe o PostgreSQL e o MailDev, e tanto a compilação (geração do jOOQ) quanto os testes usam o Testcontainers.
- **Node 24.15 ou mais novo** e **pnpm 12.21.0** (a versão está no campo `packageManager` de `client/package.json`).

O Gradle não precisa ser instalado. No Windows, use `gradlew.bat` no lugar de `./gradlew`.

## Server

Tudo a partir de `server/`:

```bash
./gradlew bootRun
```

A aplicação sobe na porta **8085** com o perfil `dev` ([[Perfis do Spring]]: log `debug` e TOTP dispensado). O `bootRun` sobe sozinho, pelo `compose.yaml`, o PostgreSQL e o MailDev:

| Serviço | Endereço |
|---|---|
| PostgreSQL 18 | `localhost:5433`, banco `webbudget`, usuário e senha `sa_webbudget` |
| MailDev | SMTP em `localhost:1025`, sem usuário nem senha, e caixa de entrada em http://localhost:1080; o server só o usa depois de você salvá-lo como servidor de e-mail ([[E-mail]]) |

Não é preciso rodar `docker compose up` à mão. Na primeira subida, o usuário `admin@webbudget.com.br` é criado com uma senha aleatória, que aparece no log; para escolher a senha, informe `ADMIN_DEFAULT_PASSWORD` ao subir:

```bash
ADMIN_DEFAULT_PASSWORD=troque-esta-senha ./gradlew bootRun
```

Outros comandos úteis:

```bash
./gradlew build            # gera o jOOQ, compila, roda os testes e o koverVerify
./gradlew test             # todos os testes
./gradlew test --tests "br.com.webbudget.server.ServerApplicationTests"   # uma classe só
./gradlew koverHtmlReport  # relatório em build/reports/kover/html/index.html
./gradlew koverVerify      # falha se a cobertura cair abaixo dos pisos
./gradlew jooqCodegen      # só gera as classes do jOOQ
./gradlew bootJar          # gera o JAR em build/libs/
```

As classes do jOOQ são regeneradas quando um changelog do Liquibase muda (`src/main/resources/db/changelog`), dentro da própria compilação.

## Client

Tudo a partir de `client/`:

```bash
pnpm install
pnpm dev
```

O Vite sobe na porta **8086** (`strictPort`: se estiver ocupada, falha em vez de trocar) e encaminha `/private` para o server em `localhost:8085`, então o server precisa estar rodando. Abra http://localhost:8086 e entre com o administrador.

```bash
pnpm lint            # oxlint e eslint, com correção automática
pnpm build           # confere os tipos (vue-tsc) e gera o dist/
pnpm test            # Vitest em modo de observação
pnpm test:run        # uma execução só
pnpm test:coverage   # uma execução com cobertura, em coverage/index.html
pnpm preview         # serve o dist/ em http://localhost:4173, com o mesmo proxy de /private
```

O Prettier (`pnpm format`) formata o `src/` inteiro; num PR, formate só os arquivos que você tocou com `pnpm exec prettier --write <arquivos>`.

## Testes

- **Server:** os testes de integração rodam contra um PostgreSQL real subido pelo Testcontainers e não usam o `compose.yaml`. Um GreenMail recebe os e-mails. A suíte precisa manter **99% de linhas, 99% de instruções e 92% de ramos**.
- **Client:** o Vitest roda com jsdom, e os testes ficam ao lado do código, em arquivos `*.test.ts`. A cobertura exigida é de **100%**.

Antes de abrir um PR, rode os mesmos comandos que o CI roda ([[Pipeline de CI]]).

## Banco de dados

Para mudar o schema, crie um **changelog novo** em `server/src/main/resources/db/changelog/changes/<ano>/<mês>/<DD-HHMM>-<descrição>.xml` e inclua-o no fim do `db.changelog-master.xml`. Nunca edite um changelog já integrado: o Liquibase registra o checksum de cada changeset aplicado e a subida quebra se ele mudar. Cada changeset traz o seu `<rollback>`.

## Parando tudo

Parar a tarefa do Gradle pode deixar a JVM da aplicação escutando na porta 8085; confira se a porta liberou e, se não, encerre o processo pelo PID. O Spring Boot costuma derrubar os contêineres `webbudget-postgres` e `webbudget-maildev` quando a aplicação encerra normalmente, mas eles podem continuar de pé se a JVM não terminar direito: nesse caso, rode `docker compose down` em `server/`.
