# Login com Google

Opcional e desligado por padrão. Desligado, o botão não aparece na tela de login.

**Ligue só numa instalação com um domínio próprio (DNS) servido em HTTPS.** O retorno do Google depende do endereço público da instância: por IP ou com uma porta no endereço, como o `http://localhost:8080` da instalação com Docker, ele não volta ao sistema, e esse uso não é suportado. O desenvolvimento local é a exceção (passo 2).

## Ligar

1. No [Google Cloud Console](https://console.cloud.google.com/), crie um **ID do cliente OAuth** do tipo aplicação web.
2. Em **URIs de redirecionamento autorizados**, cadastre o endereço público seguido de `/private/login/oauth2/code/google` (por exemplo, `https://financas.exemplo.com.br/private/login/oauth2/code/google`). Em desenvolvimento, use `http://localhost:8085/private/login/oauth2/code/google`. Se o Google responder `redirect_uri_mismatch`, a mensagem mostra o endereço que o server enviou: cadastre exatamente esse. Atrás de um proxy HTTPS, o server precisa do perfil `prod` para enviar `https`.
3. No server, defina `GOOGLE_AUTH_ENABLED=true`, `GOOGLE_CLIENT_ID` e `GOOGLE_CLIENT_SECRET`, e reinicie.

## Como as contas ficam

- **Primeiro acesso com o Google:** cria uma conta pendente, que um administrador precisa aprovar, como no auto-cadastro.
- **E-mail de uma conta que já existe:** o sistema pede a senha da conta (e o TOTP, se houver) para vinculá-las. Depois disso a conta entra só pelo Google.
- Quem entra pelo Google não informa o TOTP: o segundo fator é o do próprio Google.
- Só e-mails que o Google marca como verificados são aceitos.
