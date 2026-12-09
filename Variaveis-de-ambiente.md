# Variáveis de ambiente

O server lê a configuração do ambiente. Os padrões, em `server/src/main/resources/application.yaml`, servem ao desenvolvimento local: numa instalação, defina ao menos o banco, o endereço público e a chave do e-mail. Durações usam o formato do Spring (`60s`, `15m`, `1h`, `30d`).

## Aplicação

| Variável | Padrão | O que faz |
|---|---|---|
| `APPLICATION_PORT` | `8085` | porta do server |
| `APPLICATION_FRONTEND_URL` | `http://localhost:8086` | endereço público do sistema, usado nos links dos e-mails |
| `SPRING_PROFILES_ACTIVE` | nenhum | perfil ativo (abaixo) |
| `TZ` | o do sistema | fuso da JVM, que decide o "hoje" dos vencimentos e do período atual |
| `SCHEDULING_ENABLED` | `true` | liga as tarefas agendadas, como os avisos de vencimento |
| `GRAVATAR_ENABLED` | `true` | mostra a foto do [Gravatar](https://gravatar.com) no avatar de quem está logado; ligado, o server envia ao Gravatar o hash SHA-256 do e-mail dessa pessoa (o navegador não fala com o Gravatar) |

## Banco de dados

| Variável | Padrão | O que faz |
|---|---|---|
| `DATABASE_URL` | `localhost:5433/webbudget` | `host:porta/banco`, **sem** o prefixo `jdbc:postgresql://` |
| `DATABASE_USER` | `sa_webbudget` | usuário |
| `DATABASE_PASSWORD` | `sa_webbudget` | senha |

## E-mail

| Variável | Padrão | O que faz |
|---|---|---|
| `MAIL_ENCRYPTION_KEY` | vazio | chave que cifra a senha do SMTP no banco: 32 bytes em base64 ([[E-mail]]) |
| `MAIL_TIME_ZONE` | `America/Sao_Paulo` | fuso das datas dos e-mails e dos horários dos avisos |
| `DUE_DATE_NOTICES_DAILY_CRON` | `0 0 7 * * *` | quando sai o aviso diário de vencimento (cron do Spring, seis campos) |
| `DUE_DATE_NOTICES_WEEKLY_CRON` | `0 0 7 * * FRI` | quando sai o resumo semanal |

O servidor SMTP não é variável: ele é salvo na tela.

## Segurança

| Variável | Padrão | O que faz |
|---|---|---|
| `ADMIN_DEFAULT_PASSWORD` | vazio | senha inicial do administrador; vazia, gera uma aleatória no log |
| `TOTP_REQUIRED` | `true` | exige o segundo fator no login |
| `TRUSTED_DEVICE_EXPIRY` | `30d` | por quanto tempo um dispositivo confiável dispensa o TOTP |
| `CLIENT_IP_TRUSTED_PROXY_COUNT` | `0` | quantos proxies confiáveis estão na frente do server, lidos do `X-Forwarded-For` |
| `REMOTE_IP_HEADER` | `X-Real-IP` | cabeçalho com o endereço real do cliente, só no perfil `prod` |

Os limites de tentativa (todos dobram a duração a cada bloqueio repetido):

| Limite | Variáveis | Padrão |
|---|---|---|
| Senha errada, por e-mail e endereço | `LOGIN_LOCKOUT_MAX_ATTEMPTS`, `LOGIN_LOCKOUT_BASE_DURATION` | 5 falhas, 60 s |
| Código TOTP errado, por e-mail e endereço | `TOTP_LOCKOUT_MAX_ATTEMPTS`, `TOTP_LOCKOUT_BASE_DURATION` | 5 falhas, 60 s |
| Código TOTP errado, por conta | `TOTP_ACCOUNT_LOCKOUT_MAX_ATTEMPTS`, `TOTP_ACCOUNT_LOCKOUT_BASE_DURATION`, `TOTP_ACCOUNT_LOCKOUT_FAILURE_WINDOW` | 10 em 24 h, 15 min |
| Senha atual errada em Minha conta | `PASSWORD_CHANGE_LOCKOUT_MAX_ATTEMPTS`, `PASSWORD_CHANGE_LOCKOUT_BASE_DURATION` | 5 falhas, 60 s |
| Falhas por endereço | `IP_LOCKOUT_MAX_ATTEMPTS`, `IP_LOCKOUT_BASE_DURATION`, `IP_LOCKOUT_FAILURE_WINDOW` | 20 em 15 min, 60 s |
| Cadastros por endereço | `REGISTRATION_LIMIT_MAX_ATTEMPTS`, `REGISTRATION_LIMIT_BASE_DURATION`, `REGISTRATION_LIMIT_FAILURE_WINDOW` | 10 em 1 h, 15 min |
| Pedidos de esqueci a senha por endereço | `RECOVERY_LIMIT_MAX_ATTEMPTS`, `RECOVERY_LIMIT_BASE_DURATION`, `RECOVERY_LIMIT_FAILURE_WINDOW` | 10 em 1 h, 15 min |

## Login com Google

| Variável | Padrão | O que faz |
|---|---|---|
| `GOOGLE_AUTH_ENABLED` | `false` | liga o login com Google |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | vazios | credenciais do cliente OAuth |
| `CLIENT_BASE_URL` | o de `APPLICATION_FRONTEND_URL` | para onde o navegador volta no fim do fluxo |

Veja [[Login com Google]].

## Perfis

| Perfil | Quando usar |
|---|---|
| `dev` | desenvolvimento: log detalhado e TOTP dispensado. O `./gradlew bootRun` o ativa quando `SPRING_PROFILES_ACTIVE` não está definida. |
| `prod` | atrás de um proxy que termina o HTTPS: o cookie de sessão sai `Secure` e o endereço do cliente vem de `REMOTE_IP_HEADER`. A imagem Docker do compose já sobe com ele. |

Com `java -jar` nenhum perfil é ativado. Configure um só mecanismo de endereço para a mesma cadeia de proxies: `REMOTE_IP_HEADER` (um proxy que preenche o cabeçalho) ou `CLIENT_IP_TRUSTED_PROXY_COUNT` (proxies que acrescentam ao `X-Forwarded-For`, com `REMOTE_IP_HEADER` apontando para um cabeçalho que ninguém envia, como na [[instalação no Railway|Instalacao no Railway]]).

## Client e compose

O client não tem variável de URL da API: ele sempre chama `/private` na mesma origem. Na compilação, `VITE_APP_VERSION` define o nome da versão no menu lateral. Na imagem, `BACKEND_HOST` e `BACKEND_PORT` (padrão `server` e `8085`) dizem ao nginx onde está o server.

O `.env` do [web-budget/docker](https://github.com/web-budget/docker) tem ainda `WEBBUDGET_VERSION` (tag das imagens, padrão `latest`), `WEB_PORT` (porta no host, padrão `8080`) e `POSTGRES_DB`, `POSTGRES_USER` e `POSTGRES_PASSWORD`, que o compose repassa ao server como `DATABASE_*`.
