# E-mail

O webBudget envia e-mails de conta, de segurança e de vencimento por **SMTP**. A configuração é por variáveis de ambiente ([[Variáveis de ambiente|Variaveis de ambiente]]).

## Configuração

| Variável | Padrão |
|---|---|
| `MAIL_HOST` | `localhost` |
| `MAIL_PORT` | `1025` |
| `MAIL_USER` | `maildev` |
| `MAIL_PASSWORD` | `maildev` |
| `MAIL_DEFAULT_FROM_ADDRESS` | `noreply@webbudget.com.br` |
| `MAIL_REPLY_TO_ADDRESS` | `noreply@webbudget.com.br` |
| `MAIL_TIME_ZONE` | `America/Sao_Paulo` |
| `APPLICATION_FRONTEND_URL` | `http://localhost:8086` |

O remetente aparece como "webBudget". A conexão usa autenticação SMTP e `STARTTLS` quando o servidor o oferece. `APPLICATION_FRONTEND_URL` é o endereço público do client: os links dos e-mails (ativação, recuperação de senha, aprovação de contas pendentes) e o rodapé dependem dele, então ajuste-o numa instalação real. `MAIL_TIME_ZONE` define o fuso das datas escritas nos e-mails.

## MailDev em desenvolvimento

O `server/compose.yaml` traz o **MailDev**, que captura os e-mails sem entregá-los: SMTP em `localhost:1025` (usuário e senha `maildev`) e caixa de entrada em http://localhost:1080. É a configuração padrão do server, e o `./gradlew bootRun` o sobe sozinho ([[Desenvolvimento local]]).

## O que é enviado

São onze modelos, em português do Brasil e em inglês, no idioma do destinatário:

| E-mail | Quando sai |
|---|---|
| `account-activation` | uma conta é criada (auto-cadastro, ou por um administrador com envio de ativação); os textos mudam conforme a origem |
| `recover-password` | alguém pede a recuperação de senha |
| `user-pending-approval` | uma conta se ativa e aguarda aprovação; vai para os administradores |
| `account-approved` | um administrador aprova a conta |
| `account-blocked` | um administrador bloqueia a conta |
| `account-unblocked` | um administrador desbloqueia a conta |
| `password-changed` | a senha muda pela recuperação, por um administrador ou pela própria pessoa em Minha conta |
| `totp-reset` | um administrador reseta o TOTP |
| `google-linked` | uma conta local é vinculada ao Google |
| `due-date-daily` | todo dia às 7h, quando algum movimento em aberto vence naquele dia |
| `due-date-weekly` | toda sexta às 7h, com os movimentos em aberto que vencem na semana seguinte (segunda a domingo) |

Os três modelos de aviso de segurança (`password-changed`, `totp-reset` e `google-linked`) dizem ao dono da conta o que mudou e quando.

Os avisos de vencimento só saem quando há algo a avisar e vão para os usuários aprovados e ativos que têm a área `FINANCIAL` e não desligaram os avisos na aba Notificações de Minha conta. Os horários são cron e usam `MAIL_TIME_ZONE`: mude-os com `DUE_DATE_NOTICES_DAILY_CRON` e `DUE_DATE_NOTICES_WEEKLY_CRON` ([[Variáveis de ambiente|Variaveis de ambiente]]).

## Como o envio se comporta

- Os serviços publicam um evento, e o e-mail só sai **depois que a transação é confirmada**, de forma assíncrona. Uma operação desfeita não deixa um e-mail com link morto.
- **Uma falha de envio nunca derruba a operação.** Se o SMTP estiver fora do ar, o erro vai para o log e a conta é criada ou alterada mesmo assim.
- Cada e-mail sai em HTML e em texto puro (`multipart/alternative`), com o tema claro, e as cores são fixas porque cliente de e-mail não entende variáveis de CSS.
- O idioma do e-mail é o idioma do perfil do destinatário.
