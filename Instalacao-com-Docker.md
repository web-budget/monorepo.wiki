# Instalação com Docker

Sobe o webBudget num computador ou servidor próprio com as imagens publicadas no `ghcr.io`, sem compilar nada. Precisa só do Docker com o Compose.

O repositório [web-budget/docker](https://github.com/web-budget/docker) traz o `compose.yaml`, que sobe três containers: o PostgreSQL (`webbudget-postgres`, sem porta exposta), o server (`webbudget-server`) e o client (`webbudget-client`, o nginx que serve a interface e encaminha a API; é o único que publica porta).

## Instalar

```bash
git clone https://github.com/web-budget/docker.git webbudget
cd webbudget
cp example.env .env
```

No `.env`, ajuste:

- `WEBBUDGET_VERSION`: a tag de uma [release](https://github.com/web-budget/monorepo/releases), como `v4.0.0`. Com `latest`, o próximo `pull` traz a versão nova sem você escolher; fixar a tag deixa a atualização sob o seu controle.
- `MAIL_ENCRYPTION_KEY`: a chave da senha do SMTP ([[E-mail]]).
- `TZ`: o seu fuso.
- `APPLICATION_FRONTEND_URL`: o endereço pelo qual o sistema será acessado.

O que cada uma faz está em [[Variáveis de ambiente|Variaveis de ambiente]]. O compose só repassa ao server as variáveis do `example.env`; para usar outra, acrescente-a num `compose.override.yaml` (exemplo abaixo). Então suba:

```bash
docker compose up -d
```

A aplicação fica em `http://localhost:8080` (a porta é a `WEB_PORT`). Siga para o [[Primeiro acesso]]; a senha inicial do administrador sai em `docker compose logs server`.

## HTTPS

O nginx do client escuta em http. Para servir em https, ponha um proxy (Caddy, Traefik, nginx) na frente do `webbudget-client`, que repasse o `X-Forwarded-Proto` e acrescente o endereço do visitante ao `X-Forwarded-For`, e use o endereço público em `APPLICATION_FRONTEND_URL`.

Com dois proxies na frente do server (o seu e o nginx do client), diga ao server para ler o endereço do visitante do `X-Forwarded-For` ([[Modelo de segurança|Modelo de seguranca]]) e publique a porta do client só para o próprio host, num `compose.override.yaml` ao lado do `compose.yaml`:

```yaml
services:
  server:
    environment:
      REMOTE_IP_HEADER: X-Unused-Remote-Ip
      CLIENT_IP_TRUSTED_PROXY_COUNT: 2
  client:
    ports: !override
      - "127.0.0.1:${WEB_PORT:-8080}:80"
```

Todo acesso precisa passar pelo seu proxy: quem chega direto na porta do client escolhe o próprio `X-Forwarded-For` e, com ele, o endereço que os limites de tentativa enxergam. Se o proxy roda em outra máquina, publique a porta normalmente e deixe o firewall aceitar conexões nela só vindas do proxy.

## Backup

Os scripts da raiz do `web-budget/docker` rodam o `pg_dump` dentro do container e gravam em `backups/`:

```bash
./backup.sh            # só os dados
./backup.sh --full     # schema e dados
```

No PowerShell, `./backup.ps1`. Não há script de restauração: para recuperar uma instalação perdida, guarde o dump completo, que recria o banco inteiro.

## Atualizar

Faça um backup, troque `WEBBUDGET_VERSION` pela tag nova e rode:

```bash
docker compose pull
docker compose up -d
```

As migrações do banco rodam sozinhas na subida.
