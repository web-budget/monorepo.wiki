# Instalação no Railway

Sobe a sua instância numa nuvem gerenciada, sem servidor próprio. O passo a passo usa o [Railway](https://railway.com), mas vale para qualquer serviço que rode imagens Docker com um PostgreSQL e uma rede privada entre os containers: são três serviços, e o que muda de um provedor para outro é só onde se cadastram as variáveis.

## Serviços

Num projeto novo, crie:

| Serviço | Origem | Domínio público |
|---|---|---|
| `Postgres` | o PostgreSQL do próprio Railway | não |
| `server` | imagem `ghcr.io/web-budget/server:v4.0.0` | não |
| `client` | imagem `ghcr.io/web-budget/client:v4.0.0` | sim, na porta **80** |

Use a tag de uma [release](https://github.com/web-budget/monorepo/releases) nas duas imagens, a mesma nas duas. Só o `client` fica exposto: ele serve a interface e encaminha a API para o `server` pela rede privada.

## Variáveis do `server`

As referências `${{...}}` são a sintaxe do Railway para ler a variável de outro serviço; ajuste os nomes se os seus serviços tiverem outros.

| Variável | Valor | Por quê |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | `prod` | o server passa a confiar no https e nos cabeçalhos do proxy |
| `PORT` | `8085` | a porta em que o Railway confere a saúde do serviço |
| `SERVER_ADDRESS` | `::` | escuta em IPv6 também, que a rede privada do Railway usa |
| `DATABASE_URL` | `${{Postgres.PGHOST}}:${{Postgres.PGPORT}}/${{Postgres.PGDATABASE}}` | só `host:porta/banco`: o server acrescenta o `jdbc:postgresql://`, então a `DATABASE_URL` que o Railway gera para o Postgres não serve |
| `DATABASE_USER` | `${{Postgres.PGUSER}}` | |
| `DATABASE_PASSWORD` | `${{Postgres.PGPASSWORD}}` | |
| `APPLICATION_FRONTEND_URL` | `https://${{client.RAILWAY_PUBLIC_DOMAIN}}` | com domínio próprio, use o seu |
| `MAIL_ENCRYPTION_KEY` | a chave da senha do SMTP ([[E-mail]]) | |
| `TZ` | o seu fuso, como `America/Sao_Paulo` | |
| `REMOTE_IP_HEADER` | `X-Unused-Remote-Ip` | um cabeçalho que ninguém envia, para o endereço do visitante vir do `X-Forwarded-For` |
| `CLIENT_IP_TRUSTED_PROXY_COUNT` | `2` | a borda do Railway e o nginx do client |
| `SPRING_DATASOURCE_HIKARI_MAXLIFETIME` | `300000` | conexões mais curtas e testadas, para o pool lidar com reinícios e pausas do Postgres do Railway |
| `SPRING_DATASOURCE_HIKARI_KEEPALIVETIME` | `120000` | |
| `SPRING_DATASOURCE_HIKARI_CONNECTIONTIMEOUT` | `10000` | |
| `SPRING_DATASOURCE_HIKARI_VALIDATIONTIMEOUT` | `5000` | |

`REMOTE_IP_HEADER` e `CLIENT_IP_TRUSTED_PROXY_COUNT` fazem o limite de tentativas valer por visitante ([[Modelo de segurança|Modelo de seguranca]]). `ADMIN_DEFAULT_PASSWORD` é opcional: sem ela, a senha inicial do administrador sai no log do deploy. As demais variáveis estão em [[Variáveis de ambiente|Variaveis de ambiente]].

Nas configurações de deploy do `server`, defina o healthcheck em `/actuator/health`. A primeira subida cria o schema do banco e demora mais que as seguintes.

## Variáveis do `client`

| Variável | Valor |
|---|---|
| `BACKEND_HOST` | `${{server.RAILWAY_PRIVATE_DOMAIN}}` |

A porta do server (`BACKEND_PORT`) já vem `8085` na imagem.

## Depois do deploy

Abra o domínio do `client` e siga o [[Primeiro acesso]]. Para o login com Google, o endereço de retorno é o domínio público ([[Login com Google]]).

## Atualizar

Ative os backups do volume do `Postgres` antes da primeira atualização. Para trocar de versão, mude a tag da imagem na origem do `server` e, depois que ele subir, na do `client`. As migrações do banco rodam sozinhas na subida do server.
