# Compilar a partir do código-fonte

Para rodar código que ainda não saiu numa release, ou uma versão própria com as suas alterações, compile o [monorepo](https://github.com/web-budget/monorepo). O caminho mais curto é o repositório [web-budget/docker](https://github.com/web-budget/docker): os scripts de `build-from-source/` baixam o monorepo, constroem as duas imagens localmente e um compose sobe o webBudget com elas. Para instalar uma versão **publicada** (`v4.0.0-rc1` em diante), use as imagens do `ghcr.io`, sem compilar: veja [[Instalação com Docker|Instalacao com Docker]] e [[Lançamentos|Lancamentos]]. Para mexer no código em vez de só rodá-lo, veja [[Desenvolvimento local]].

## Com Docker: o repositório web-budget/docker

### Pré-requisitos

| Ferramenta | Versão | Observação |
|---|---|---|
| Git | qualquer | para clonar o `web-budget/docker` e para o script baixar o monorepo |
| Docker | recente | ligado: a geração das classes do jOOQ sobe um PostgreSQL descartável (Testcontainers), e a imagem do client é construída com ele |
| JDK | 25 | para o Gradle wrapper do server; definido no `toolchain` de `server/build.gradle.kts` |

O Gradle não precisa ser instalado: o projeto traz o wrapper (`gradlew`, `gradlew.bat`), que baixa a versão certa na primeira execução. Sem o Git, o JDK ou o Docker ligado, o script para no começo dizendo o que falta.

### Construir e subir

```bash
git clone https://github.com/web-budget/docker.git
cd docker
./build-from-source/build.sh
cd build-from-source
docker compose up -d
```

No PowerShell, troque o script por `./build-from-source/build.ps1`. O script baixa o monorepo em `build-from-source/.source/` (apagando o download anterior), constrói as imagens `webbudget/server` e `webbudget/client` e mostra o próximo passo; a aplicação sobe em <http://localhost:8080> (a porta é a do `WEB_PORT`).

### Escolher o código

Duas variáveis, no `.env` da pasta `build-from-source/` (copiado do `example.env`) ou no ambiente, escolhem o código que vira imagem. Todas as variáveis do compose estão em [[Variáveis de ambiente|Variaveis de ambiente]].

| Variável | Padrão | O que faz |
|---|---|---|
| `WEBBUDGET_REF` | `main` | branch ou tag do monorepo a baixar (por exemplo `v4.0.0-rc1`); o nome também aparece no menu lateral da aplicação |
| `WEBBUDGET_SOURCE` | vazia | caminho de um clone local do monorepo; quando informado, nada é baixado e o código entra como está, com as mudanças locais |

Por exemplo, para uma tag sem imagem publicada:

```bash
WEBBUDGET_REF=v4.0.0-rc1 ./build-from-source/build.sh
```

E para o clone local em `~/monorepo`:

```bash
WEBBUDGET_SOURCE=~/monorepo ./build-from-source/build.sh
```

## Sem Docker: passo a passo manual

As seções abaixo compilam e rodam as duas partes à mão, sem imagens e sem os scripts do `web-budget/docker`: o JAR do server e o `dist/` do client.

### Pré-requisitos

| Ferramenta | Versão | Observação |
|---|---|---|
| Git | qualquer | para clonar o repositório |
| JDK | 25 | definido no `toolchain` de `server/build.gradle.kts` |
| Docker | recente | **também para compilar o server**: a geração das classes do jOOQ sobe um PostgreSQL descartável (Testcontainers) |
| Node | 24.15 ou mais novo | campo `engines` de `client/package.json` |
| pnpm | 12.21.0 | campo `packageManager` de `client/package.json` |

### Baixar o código

```bash
git clone https://github.com/web-budget/monorepo.git
cd monorepo
```

Para uma versão específica, troque para a tag ou o commit desejado antes de compilar (`git checkout v4.0.0-rc1`). Sem trocar, o `main` traz o trabalho mais recente.

### 1. Compilar o server

A partir de `server/`, com o Docker ligado:

```bash
cd server
./gradlew bootJar
```

No Windows, use `gradlew.bat bootJar`.

O resultado é um único JAR executável em `server/build/libs/server.jar`. O número da versão do `build.gradle.kts` não acompanha as tags do repositório.

### 2. Compilar o client

A partir de `client/`:

```bash
cd client
pnpm install --frozen-lockfile
pnpm build
```

O `pnpm build` confere os tipos (`vue-tsc`) e gera os arquivos estáticos em `client/dist/`. Para que a versão apareça na interface, informe-a na compilação, como faz o workflow de release:

```bash
VITE_APP_VERSION=v4.0.0-rc1 pnpm build
```

Sem a variável, a interface mostra `dev`.

### 3. Preparar o banco e o e-mail

O server precisa de um **PostgreSQL 18**. Os e-mails (de conta e de aviso de segurança) saem por um servidor **SMTP** que o administrador configura na tela depois da subida ([[E-mail]]); sem ele, nada é enviado e o resto funciona. O esquema do banco é criado e atualizado sozinho pelo Liquibase na subida.

Para experimentar, o `server/compose.yaml` sobe os dois, com a configuração que o server já usa por padrão:

```bash
cd server
docker compose up -d
```

| Serviço | Endereço | Para quê |
|---|---|---|
| PostgreSQL 18 | `localhost:5433`, banco `webbudget`, usuário e senha `sa_webbudget` | dados |
| MailDev | SMTP em `localhost:1025`, caixa de entrada em <http://localhost:1080> | captura os e-mails enviados, sem entregá-los |

Em uso real, aponte o server para o seu próprio PostgreSQL pelas variáveis da próxima seção e configure o SMTP pela tela ([[E-mail]]).

### 4. Rodar o server

Com o banco no ar, a partir de `server/`:

```bash
ADMIN_DEFAULT_PASSWORD=troque-esta-senha \
TOTP_REQUIRED=false \
APPLICATION_FRONTEND_URL=http://localhost:4173 \
java -jar build/libs/server.jar
```

O server escuta na porta 8085. Na primeira subida, ele cria o usuário `admin@webbudget.com.br`:

- com a senha de `ADMIN_DEFAULT_PASSWORD`, se a variável for informada;
- ou com uma senha aleatória, que aparece no log (`Initial password is ...`), se não for.

Troque a senha depois do primeiro acesso.

`TOTP_REQUIRED=false` dispensa a verificação em dois fatores, útil só para experimentar. Sem ela (o padrão é `true`), o primeiro acesso pede o cadastro de um aplicativo autenticador. `APPLICATION_FRONTEND_URL` é o endereço público do client, usado nos links dos e-mails.

#### Variáveis de ambiente

As principais, com os padrões de `server/src/main/resources/application.yaml` (que lista todas):

| Variável | Padrão | O que faz |
|---|---|---|
| `DATABASE_URL` | `localhost:5433/webbudget` | `host:porta/banco` do PostgreSQL (sem o prefixo `jdbc:postgresql://`) |
| `DATABASE_USER` | `sa_webbudget` | usuário do banco |
| `DATABASE_PASSWORD` | `sa_webbudget` | senha do banco |
| `APPLICATION_PORT` | `8085` | porta do server |
| `APPLICATION_FRONTEND_URL` | `http://localhost:8086` | endereço do client, usado nos links dos e-mails |
| `MAIL_ENCRYPTION_KEY` | vazio | chave que cifra a senha do SMTP salva no banco (32 bytes em base64, `openssl rand -base64 32`); o servidor de e-mail se configura na tela, veja [[E-mail]] |
| `MAIL_TIME_ZONE` | `America/Sao_Paulo` | fuso horário usado nos e-mails |
| `ADMIN_DEFAULT_PASSWORD` | vazio (senha aleatória) | senha inicial do administrador |
| `TOTP_REQUIRED` | `true` | exige verificação em dois fatores |
| `GOOGLE_AUTH_ENABLED` | `false` | habilita o acesso com Google |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | vazios | credenciais do acesso com Google |

O perfil ativo vem de `SPRING_PROFILES_ACTIVE`. O `bootRun` usa o perfil `dev` (log detalhado e TOTP dispensado); com `java -jar`, nenhum perfil é ativado por padrão.

### 5. Servir o client

O client é um conjunto de arquivos estáticos que chama a API em `/private/v1`, **no mesmo endereço de onde foi carregado**. Por isso, quem serve o `dist/` precisa encaminhar `/private` para o server e devolver o `index.html` para as rotas da aplicação.

Para experimentar, o próprio Vite faz as duas coisas (o encaminhamento de `/private` para `localhost:8085` já está no `vite.config.ts`). A partir de `client/`:

```bash
pnpm preview
```

Abra <http://localhost:4173> e entre com `admin@webbudget.com.br` e a senha definida na etapa anterior.

Em um servidor de verdade, use o servidor web de sua preferência (nginx, Caddy, Apache) com o `dist/` como raiz, `/private` encaminhado para a porta do server e `index.html` como resposta das demais rotas. Ajuste `APPLICATION_FRONTEND_URL` para o endereço público.

## Conferir a compilação

Se quiser conferir que o código compilado está saudável, rode os testes antes de subir:

```bash
cd server && ./gradlew test      # precisa do Docker
cd client && pnpm test:run
```

Os detalhes de testes e cobertura estão em [[Desenvolvimento local]].
