# Instalação com Docker

Como instalar o webBudget com as imagens publicadas no `ghcr.io`, sem compilar nada. Para rodar uma versão da `main` ainda não lançada, veja [[Compilar a partir do código-fonte|Compilar do codigo fonte]].

## O que sobe

O `compose.yaml` do repositório [web-budget/docker](https://github.com/web-budget/docker) sobe três containers numa rede só:

| Container | Imagem | Papel |
|---|---|---|
| `webbudget-postgres` | `postgres:18-alpine` | banco de dados, com o volume `postgres-data`; não publica porta |
| `webbudget-server` | `ghcr.io/web-budget/server` | a API (Spring Boot, porta 8085 só dentro da rede) |
| `webbudget-client` | `ghcr.io/web-budget/client` | o nginx que serve a interface e encaminha `/private` para o server; é o único que publica porta (8080 por padrão) |

Os pré-requisitos são o Docker com o Compose, o `compose.yaml` e o `example.env` do repositório [web-budget/docker](https://github.com/web-budget/docker).

## Instalar

1. Clone o [web-budget/docker](https://github.com/web-budget/docker) (ou baixe só o `compose.yaml` e o `example.env`) e copie o `example.env` para `.env`, na mesma pasta do `compose.yaml`:

```bash
git clone https://github.com/web-budget/docker.git webbudget
cd webbudget
cp example.env .env
```

2. Informe a versão no `.env`: `WEBBUDGET_VERSION=v4.0.0-rc1`, ou a tag da release que quiser. A tag `latest` só existe a partir do `v4.0.0`, porque os RCs são publicados como prerelease e não a movem (veja [[Lançamentos|Lancamentos]]). Sem a variável, o compose pede a `latest`, que até lá não existe.
3. Gere a `MAIL_ENCRYPTION_KEY` e ajuste o fuso e o endereço público (as seções abaixo).
4. Suba tudo:

```bash
docker compose up -d
```

5. Abra <http://localhost:8080>.

Os pacotes `ghcr.io/web-budget/server` e `ghcr.io/web-budget/client` precisam estar públicos para o `docker compose up` baixá-los sem login.

## Variáveis do `.env`

O `example.env` traz todas, com os padrões que funcionam de saída, menos a `MAIL_ENCRYPTION_KEY`, que você gera. As do compose:

| Variável | Padrão | O que faz |
|---|---|---|
| `WEBBUDGET_VERSION` | `latest` | tag das imagens do server e do client |
| `WEB_PORT` | `8080` | porta da aplicação no host |
| `TZ` | `America/Sao_Paulo` | fuso do server: decide o "hoje" do financeiro (vencimentos, períodos, avisos) |
| `APPLICATION_FRONTEND_URL` | `http://localhost:8080` | endereço público, usado nos links dos e-mails e no retorno do login com Google |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | `webbudget`, `sa_webbudget`, `sa_webbudget` | banco; o server recebe os mesmos valores |

As demais (`ADMIN_DEFAULT_PASSWORD`, `TOTP_REQUIRED`, `GOOGLE_*`, `MAIL_ENCRYPTION_KEY`, `MAIL_TIME_ZONE`) são as do server, descritas em [[Variáveis de ambiente|Variaveis de ambiente]].

### E-mail

O servidor de e-mail não vai no `.env`: depois do primeiro acesso, o administrador o configura na tela **Configurações → E-mail**, manda um e-mail de teste e liga o envio, sem reiniciar nada. No `.env` vai só a `MAIL_ENCRYPTION_KEY`, a chave que cifra a senha do SMTP no banco. Gere uma e cole no `.env`:

```bash
openssl rand -base64 32
```

Guarde a chave: perdê-la ou trocá-la obriga a digitar a senha do SMTP de novo. Sem a chave o server sobe, mas não salva a senha do SMTP.

Enquanto não há servidor salvo, ou com o envio desligado, nenhum e-mail sai (conta, recuperação de senha, avisos de vencimento) e o resto do sistema funciona normalmente. Veja [[E-mail]].

### Fuso

A imagem do server não fixa o fuso da JVM: ele vem da variável `TZ` do container. Mantenha o fuso de quem usa o sistema, porque é ele que define qual é "hoje" para os vencimentos e para o período aberto.

## Primeiro acesso

Na primeira subida, o server cria o usuário `admin@webbudget.com.br`:

- com a senha de `ADMIN_DEFAULT_PASSWORD`, se a variável estiver preenchida;
- ou com uma senha aleatória, que aparece no log: `docker compose logs server`.

Entre em <http://localhost:8080> e troque a senha depois do primeiro acesso. Com `TOTP_REQUIRED=true` (o padrão), o primeiro acesso pede o cadastro de um aplicativo autenticador. Para um cadastro inicial de centros de custo e classificações, veja [[Sample data]]: o `sample-data/load-sample-data.sh` (ou `.ps1`) usa o container `webbudget-postgres` por padrão, o mesmo deste compose, então roda sem parâmetros contra a instalação.

## Backup

Os scripts `backup.sh` e `backup.ps1`, na raiz do repositório [web-budget/docker](https://github.com/web-budget/docker), rodam o `pg_dump` dentro do container `webbudget-postgres` e copiam o arquivo para `backups/webbudget-backup-AAAAMMDD-HHMMSS.sql`:

```bash
./backup.sh            # só os dados (padrão)
./backup.sh --full     # schema e dados
```

No PowerShell, `./backup.ps1` e `./backup.ps1 --full`. O dump só de dados restaura num banco já migrado (o Liquibase cria o schema na subida); o completo serve à recuperação de desastre. Um nome de container no fim do comando troca o padrão, e `DB_NAME` e `DB_USER` (padrão `webbudget` e `sa_webbudget`) vêm do ambiente. Não há script de restauração.

## Atrás de um proxy HTTPS

O nginx do client escuta em http. Para servir em https, ponha um proxy (Caddy, Traefik, nginx) na frente do container `webbudget-client` e:

- aponte o proxy para a porta 80 do `webbudget-client` (ou para a `WEB_PORT`) e repasse o `X-Forwarded-Proto`;
- defina `APPLICATION_FRONTEND_URL` com o endereço público (`https://orcamento.exemplo.com.br`), para os links dos e-mails e o retorno do login com Google;
- o compose já roda o server no perfil `prod` ([[Perfis do Spring]]): o Tomcat lê o endereço real do cliente do `X-Real-IP` que o nginx do client envia, e `CLIENT_IP_TRUSTED_PROXY_COUNT` fica em `0`. Se o proxy da frente é quem apresenta o cliente, ele precisa entregar o endereço real ao nginx do client (por exemplo, trocando `$remote_addr` pelo cabeçalho que ele manda), senão todos os acessos parecem vir do proxy e dividem o bloqueio por endereço. Veja [[Modelo de segurança|Modelo de seguranca]].

## Atualizar

Troque `WEBBUDGET_VERSION` no `.env` pela tag nova e rode:

```bash
docker compose pull
docker compose up -d
```

O server aplica as migrações novas do Liquibase na subida. Faça um backup (seção acima) antes de atualizar.
