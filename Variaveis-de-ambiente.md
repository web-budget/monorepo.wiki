# Variáveis de ambiente

O server lê a configuração de variáveis de ambiente, com os padrões de `server/src/main/resources/application.yaml` (o arquivo que lista todas). Os padrões servem ao desenvolvimento local: numa instalação própria, defina ao menos o banco, o e-mail e o endereço do client. Durações usam o formato do Spring (`60s`, `15m`, `1h`, `30d`).

## Aplicação

| Variável | Padrão | O que faz |
|---|---|---|
| `APPLICATION_PORT` | `8085` | porta do server |
| `APPLICATION_FRONTEND_URL` | `http://localhost:8086` | endereço público do client, usado nos links e no rodapé dos e-mails |
| `SPRING_PROFILES_ACTIVE` | nenhum (o `bootRun` usa `dev`) | perfil ativo, veja [[Perfis do Spring]] |
| `REMOTE_IP_HEADER` | `X-Real-IP` | cabeçalho com o endereço real do cliente; só vale no perfil `prod` |
| `SCHEDULING_ENABLED` | `true` | liga as tarefas agendadas, como os avisos de vencimento por e-mail |
| `DEMO_MODE_ENABLED` | `false` | liga o modo demonstração, com as travas da [[demonstração|Demonstracao]]; o perfil `railway` já o liga |

## Banco de dados

| Variável | Padrão | O que faz |
|---|---|---|
| `DATABASE_URL` | `localhost:5433/webbudget` | `host:porta/banco` do PostgreSQL, sem o prefixo `jdbc:postgresql://` |
| `DATABASE_USER` | `sa_webbudget` | usuário |
| `DATABASE_PASSWORD` | `sa_webbudget` | senha |

## E-mail

| Variável | Padrão | O que faz |
|---|---|---|
| `MAIL_ENCRYPTION_KEY` | vazio | chave que cifra a senha do SMTP no banco: 32 bytes em base64 (`web-budget.mail.encryption-key`) |
| `MAIL_TIME_ZONE` | `America/Sao_Paulo` | fuso das datas escritas nos e-mails e dos horários dos avisos de vencimento |
| `DUE_DATE_NOTICES_DAILY_CRON` | `0 0 7 * * *` | quando sai o aviso diário de vencimento (cron do Spring, seis campos) |
| `DUE_DATE_NOTICES_WEEKLY_CRON` | `0 0 7 * * FRI` | quando sai o resumo semanal de vencimentos |

O servidor SMTP, o remetente e o responder-para não são variáveis: o administrador os salva na tela Configurações → E-mail, e o server os lê do banco a cada envio ([[E-mail]]).

A `MAIL_ENCRYPTION_KEY` vem vazia. Sem ela o server sobe e envia e-mails, mas não consegue salvar a senha do SMTP (um servidor sem usuário e senha continua valendo). Para gerar uma chave:

```bash
openssl rand -base64 32
```

Uma chave que não está em base64, ou que não tem 32 bytes, impede o server de subir. Guarde a chave: perdê-la ou trocá-la deixa a senha salva ilegível, e é preciso digitar a senha do SMTP de novo na tela.

## Segurança

| Variável | Padrão | O que faz |
|---|---|---|
| `ADMIN_DEFAULT_PASSWORD` | vazio | senha inicial do administrador; vazio gera uma aleatória, mostrada no log |
| `TOTP_REQUIRED` | `true` | exige o segundo fator no login |
| `TRUSTED_DEVICE_EXPIRY` | `30d` | validade de um dispositivo confiável |
| `LOGIN_LOCKOUT_MAX_ATTEMPTS` | `5` | falhas de senha (por e-mail e endereço) antes do bloqueio |
| `LOGIN_LOCKOUT_BASE_DURATION` | `60s` | duração do primeiro bloqueio de senha |
| `PASSWORD_CHANGE_LOCKOUT_MAX_ATTEMPTS` | `5` | falhas da senha atual (em Minha conta) antes do bloqueio |
| `PASSWORD_CHANGE_LOCKOUT_BASE_DURATION` | `60s` | duração do primeiro bloqueio da troca de senha |
| `TOTP_LOCKOUT_MAX_ATTEMPTS` | `5` | falhas de código TOTP antes do bloqueio |
| `TOTP_LOCKOUT_BASE_DURATION` | `60s` | duração do primeiro bloqueio de TOTP |
| `IP_LOCKOUT_MAX_ATTEMPTS` | `20` | falhas por endereço antes do bloqueio |
| `IP_LOCKOUT_BASE_DURATION` | `60s` | duração do primeiro bloqueio por endereço |
| `IP_LOCKOUT_FAILURE_WINDOW` | `15m` | janela em que as falhas por endereço contam |
| `REGISTRATION_LIMIT_MAX_ATTEMPTS` | `10` | tentativas de cadastro por endereço |
| `REGISTRATION_LIMIT_BASE_DURATION` | `15m` | duração do primeiro bloqueio de cadastro |
| `REGISTRATION_LIMIT_FAILURE_WINDOW` | `1h` | janela das tentativas de cadastro |
| `CLIENT_IP_TRUSTED_PROXY_COUNT` | `0` | quantos proxies confiáveis estão na frente do server (no perfil `railway` o padrão é `2`) |

Cada bloqueio repetido dobra a duração. Veja [[Modelo de segurança|Modelo de seguranca]].

## Login com Google

| Variável | Padrão | O que faz |
|---|---|---|
| `GOOGLE_AUTH_ENABLED` | `false` | liga o login com Google |
| `GOOGLE_CLIENT_ID` | vazio | ID do cliente OAuth |
| `GOOGLE_CLIENT_SECRET` | vazio | segredo do cliente OAuth |
| `CLIENT_BASE_URL` | o valor de `APPLICATION_FRONTEND_URL` | para onde o navegador volta ao fim do fluxo |

Veja [[Login com Google]].

## Client (na compilação)

| Variável | Padrão | O que faz |
|---|---|---|
| `VITE_APP_VERSION` | vazio (a interface mostra `dev`) | versão exibida no menu lateral; informe-a ao rodar `pnpm build` |

O client não tem variável para a URL da API: ele sempre fala com `/private/v1` na mesma origem.

## Compose e scripts de instalação

As variáveis abaixo são do `compose.yaml`, do `build-from-source/` e do `.env` (copiado do `example.env`), todos do repositório [web-budget/docker](https://github.com/web-budget/docker), não do Spring: o compose as lê e repassa o que o server precisa ([[Instalação com Docker|Instalacao com Docker]]).

| Variável | Padrão | O que faz |
|---|---|---|
| `WEBBUDGET_VERSION` | `latest` | tag das imagens `ghcr.io/web-budget/server` e `ghcr.io/web-budget/client`; a `latest` aponta para a última versão lançada (veja [[Lançamentos|Lancamentos]]) |
| `WEB_PORT` | `8080` | porta da aplicação no host (nginx do client) |
| `WEBBUDGET_REF` | `main` | branch ou tag do monorepo que o `build.sh` e o `build.ps1` baixam, só no `build-from-source/`; o nome também vira a versão mostrada no menu lateral ([[Compilar a partir do código-fonte|Compilar do codigo fonte]]) |
| `WEBBUDGET_SOURCE` | vazia | caminho de um clone local do monorepo, só no `build-from-source/`; quando informado, o build usa esse código como está e não baixa nada |
| `SERVER_IMAGE_TAG` | `latest` | tag da imagem local `webbudget/server`, só no `build-from-source/` |
| `CLIENT_IMAGE_TAG` | `latest` | tag da imagem local `webbudget/client`, só no `build-from-source/` |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | `webbudget`, `sa_webbudget`, `sa_webbudget` | banco do container do Postgres; o compose repassa os mesmos valores ao server como `DATABASE_*` |

O `TZ` e as demais variáveis do server estão nas seções acima e na [[Instalação com Docker|Instalacao com Docker]].

## Fuso do container

| Variável | Padrão | O que faz |
|---|---|---|
| `TZ` | o do container (o compose usa `America/Sao_Paulo`) | fuso da JVM do server, que decide o "hoje" do financeiro (vencimentos, período atual, avisos). A imagem do server não fixa o fuso. |
