# Login com Google

O login com Google é opcional e vem **desligado**. Com ele desligado, nenhuma rota muda: `/private/oauth2/authorization/google` e `POST /private/v1/auth/google/link` respondem `404`, e a tela de login não mostra o botão. O modelo de segurança está em [[Modelo de segurança|Modelo de seguranca]].

## Ligando

1. No [Google Cloud Console](https://console.cloud.google.com/), crie um **ID do cliente OAuth** do tipo aplicação web.
2. Cadastre, em **URIs de redirecionamento autorizados**, o endereço do sistema acrescido de `/private/login/oauth2/code/google`. O endereço é o que o server enxerga como a própria base: em desenvolvimento, o proxy do Vite reescreve o `Host` para o do server, então use `http://localhost:8085/private/login/oauth2/code/google`; numa instalação própria, o endereço público (`https://seu-dominio/private/login/oauth2/code/google`), com o perfil `prod` e o proxy repassando o https. Se o Google responder `redirect_uri_mismatch`, a mensagem mostra o endereço que o server enviou: cadastre exatamente esse.
3. Informe as variáveis ao server:

```bash
GOOGLE_AUTH_ENABLED=true \
GOOGLE_CLIENT_ID=... \
GOOGLE_CLIENT_SECRET=... \
APPLICATION_FRONTEND_URL=https://seu-dominio \
java -jar server-0.0.1-SNAPSHOT.jar
```

`CLIENT_BASE_URL` (padrão: o valor de `APPLICATION_FRONTEND_URL`) é o endereço para onde o server leva o navegador ao fim do fluxo. O fluxo inteiro passa por `/private`, então ele funciona atrás do mesmo proxy do restante da API.

Não é preciso ter acesso ao Google para subir o server: o cliente OAuth é configurado sem consulta de rede na subida.

## Como o fluxo funciona

- O botão **Entrar com Google** só aparece quando o server responde `googleAuthEnabled: true` em `GET /private/v1/auth/config`.
- O server só aceita contas cujo e-mail o Google marca como **verificado**. Qualquer outra resposta é falha de login e nada é criado, aberto ou vinculado.
- **Conta já vinculada** (pelo identificador do Google): entra, desde que esteja ativa e não bloqueada, **sem pedir o TOTP**, porque o segundo fator é o próprio Google.
- **Conta nova:** cria um usuário `PENDING`, já ativo (o Google verificou o e-mail), com o provedor `GOOGLE`, sem senha e sem áreas. Os administradores são avisados por e-mail, e a pessoa só enxerga a tela de aguardando aprovação até um administrador aprová-la.
- **E-mail de uma conta local existente:** o server não loga. Ele devolve um token de vínculo de 10 minutos, guardado só na memória, e o client pede a **senha da conta local** (e o código TOTP, se a conta tem TOTP e o dispositivo não é confiável). Com tudo certo, a conta passa a ser do Google: a senha é apagada, as outras sessões da conta caem e a pessoa recebe o e-mail `google-linked`. Senha errada, código errado e conta desativada **invalidam o token**: é preciso entrar com o Google de novo.
- Falhas voltam ao client com `?error=oauth_failed` ou `?error=email_in_use`, sem o e-mail na URL.

## Depois de vincular

A conta entra só pelo Google e não pede mais TOTP. A recuperação de senha por e-mail ainda pode dar uma senha a ela, e então ela volta a entrar por senha (e TOTP, se ligado). Não há foto de perfil.
