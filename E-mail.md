# E-mail

O webBudget envia por SMTP os e-mails de conta (ativação, recuperação de senha, aprovação), os avisos de segurança e os avisos de vencimento, no idioma de cada usuário. O servidor SMTP é configurado na aplicação, não em variáveis, e vale na hora, sem reiniciar.

## Configurar

1. Defina a `MAIL_ENCRYPTION_KEY` no server, gerada com `openssl rand -base64 32`. Ela cifra a senha do SMTP no banco. **Guarde a chave:** perdê-la ou trocá-la obriga a digitar a senha do SMTP de novo. Sem ela o server sobe, mas só aceita servidores sem senha; uma chave inválida impede o server de subir.
2. Como administrador, em **Configurações → E-mail**, salve o servidor, mande um e-mail de teste e ligue o envio. O teste mostra o motivo quando o servidor recusa.

A senha salva nunca volta para a tela: para trocar outros dados sem mexer nela, deixe o campo em branco.

## Comportamento

- Sem servidor salvo, ou com o envio desligado, nenhum e-mail sai: o auto-cadastro e a recuperação de senha param, porque dependem do link enviado, e o resto funciona.
- Uma falha de envio nunca desfaz a operação: o erro vai para o log.
- Os **avisos de vencimento** saem todo dia às 7h, quando algo vence no dia, e toda sexta às 7h, com a semana seguinte. Vão para quem tem a área `FINANCIAL` e não os desligou em Minha conta. Os horários se mudam pelas [[variáveis de ambiente|Variaveis de ambiente]].
