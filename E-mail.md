# E-mail

O webBudget envia e-mails de conta, de segurança e de vencimento por **SMTP**. O servidor de e-mail é configurado pela aplicação, e não por variáveis de ambiente: o administrador o salva no banco, liga e desliga o envio e manda um e-mail de teste, sem reiniciar o server.

## Configurar o servidor

1. Defina a `MAIL_ENCRYPTION_KEY` no ambiente do server (no `.env` do [web-budget/docker](https://github.com/web-budget/docker) numa instalação com Docker). Ela cifra a senha do SMTP no banco; para gerá-la e para o que acontece sem ela, veja [[Variáveis de ambiente|Variaveis de ambiente]].
2. Entre como administrador, abra **Configurações → E-mail** e salve o servidor: endereço, porta, segurança (Nenhuma, STARTTLS ou SSL/TLS), usuário e senha (opcionais), o e-mail e o nome do remetente (o nome padrão é "webBudget") e o endereço de resposta, se quiser um.
3. Mande um **e-mail de teste**. Ele sai na hora, no seu idioma, e mostra o motivo quando o servidor recusa.
4. **Ligue o envio.** Só dá para ligar com um servidor salvo, e dá para desligar sempre; o teste funciona mesmo com o envio desligado.

A senha salva nunca volta nas respostas da API: para trocar o servidor sem mexer na senha, deixe o campo em branco. Apagar o usuário apaga também a senha, e trocar o usuário sem informar uma senha nova também, para a senha do usuário anterior não passar ao novo.

O e-mail de teste diz por que não saiu: sem servidor salvo, com uma senha salva e sem a `MAIL_ENCRYPTION_KEY`, com uma senha que a chave atual não decifra (a chave foi trocada) ou com a recusa do próprio servidor SMTP. Nos dois casos da chave, digite a senha de novo depois de acertar a `MAIL_ENCRYPTION_KEY`.

**Sem servidor salvo, ou com o envio desligado, nenhum e-mail sai e o resto do sistema funciona normalmente**: o auto-cadastro, a recuperação de senha e os demais fluxos continuam na tela, e o server só registra no log que o envio foi ignorado (`WARN` quando o e-mail não está configurado, `INFO` quando está desligado).

`APPLICATION_FRONTEND_URL` continua sendo uma variável: é o endereço público do client, e os links dos e-mails (ativação, recuperação de senha, aprovação de contas pendentes) e o rodapé dependem dele, então ajuste-o numa instalação real. `MAIL_TIME_ZONE` define o fuso das datas escritas nos e-mails.

## MailDev em desenvolvimento

O `server/compose.yaml` traz o **MailDev**, que captura os e-mails sem entregá-los: SMTP em `localhost:1025`, sem usuário nem senha, e caixa de entrada em http://localhost:1080. O `./gradlew bootRun` o sobe sozinho ([[Desenvolvimento local]]), mas o server não o usa até você salvar o servidor: em Configurações → E-mail (ou em `PUT /private/v1/administration/mail-settings`), informe `localhost`, porta `1025`, segurança Nenhuma e nenhum usuário, e ligue o envio. A configuração fica no banco de desenvolvimento.

## O que é enviado

São doze modelos, em português do Brasil e em inglês, no idioma do destinatário:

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
| `mail-test` | um administrador manda o e-mail de teste em Configurações → E-mail |

Os três modelos de aviso de segurança (`password-changed`, `totp-reset` e `google-linked`) dizem ao dono da conta o que mudou e quando.

Os avisos de vencimento só saem quando há algo a avisar e vão para os usuários aprovados e ativos que têm a área `FINANCIAL` e não desligaram os avisos na aba Notificações de Minha conta. O envio só acontece com o servidor salvo e o envio ligado ([acima](#configurar-o-servidor)). Os horários são cron e usam `MAIL_TIME_ZONE`: mude-os com `DUE_DATE_NOTICES_DAILY_CRON` e `DUE_DATE_NOTICES_WEEKLY_CRON` ([[Variáveis de ambiente|Variaveis de ambiente]]).

## Como o envio se comporta

- Os serviços publicam um evento, e o e-mail só sai **depois que a transação é confirmada**, de forma assíncrona. Uma operação desfeita não deixa um e-mail com link morto.
- **Uma falha de envio nunca derruba a operação.** Se o SMTP estiver fora do ar, o erro vai para o log e a conta é criada ou alterada mesmo assim. O e-mail de teste é a exceção: ele é síncrono e devolve o motivo da falha ao administrador.
- A configuração é lida do banco a cada envio, então trocar o servidor vale na hora, sem reiniciar.
- Cada e-mail sai em HTML e em texto puro (`multipart/alternative`), com o tema claro, e as cores são fixas porque cliente de e-mail não entende variáveis de CSS.
- O idioma do e-mail é o idioma do perfil do destinatário.
