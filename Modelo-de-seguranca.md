# Modelo de segurança

O que quem administra uma instância precisa saber sobre contas, sessões e proteção do login. Os valores ajustáveis estão em [[Variáveis de ambiente|Variaveis de ambiente]].

## Contas

- **Auto-cadastro com aprovação.** Qualquer pessoa pode se cadastrar e ativar a conta pelo e-mail, mas ela só enxerga o sistema depois que um administrador a aprova e escolhe as áreas. Os administradores são avisados por e-mail quando uma conta ativada espera aprovação.
- **Situações:** pendente, aprovada e bloqueada. Bloquear derruba as sessões abertas da conta.
- **O administrador não age sobre a própria conta** (bloquear, remover, trocar as áreas, resetar o TOTP), para a instância não ficar sem administrador.

## Sessão

- A sessão é um cookie (`HttpOnly`, `SameSite=Lax`), guardada **na memória do server**: reiniciar o server desconecta todo mundo. Expira depois de 60 minutos sem uso.
- As permissões são relidas do banco a cada requisição: bloquear, remover ou trocar a senha de uma conta vale na hora, sem esperar a sessão expirar.
- O CSRF fica ligado.

## Segundo fator

O TOTP, com aplicativo autenticador, é obrigatório por padrão. Depois de um código certo, o usuário pode confiar no dispositivo, que dispensa o código por 30 dias; cada um revoga os seus dispositivos em **Minha conta → Segurança**. Um administrador pode resetar o TOTP de alguém, que então cadastra de novo.

## Limite de tentativas

Senha, TOTP, troca de senha, cadastro e esqueci a senha têm limites de tentativa com bloqueio progressivo (HTTP `429`). A senha é contada por e-mail **e** endereço, então um atacante bloqueia o próprio endereço, nunca o dono da conta. O TOTP também é contado por conta, qualquer que seja o endereço (10 códigos errados em 24 horas): quem já tem a senha não ganha mais palpites trocando de endereço, mas pode travar a etapa do TOTP do dono por até cerca de 8 horas. O dono passa com um dispositivo confiável, e o reset do TOTP pelo administrador zera a contagem. Os contadores ficam na memória.

Isso depende de o server enxergar o endereço real do visitante. **Atrás de um proxy, configure como ele chega** (perfil `prod` com `REMOTE_IP_HEADER` ou `CLIENT_IP_TRUSTED_PROXY_COUNT`); sem isso, todos os acessos parecem vir do proxy e se bloqueiam juntos. Com a contagem de proxies ligada, o server confia no `X-Forwarded-For`, então ninguém pode alcançar o client sem passar pelo proxy ([[Instalação com Docker|Instalacao com Docker]], seção HTTPS).

## Dados sensíveis

- Senhas com BCrypt.
- A senha do SMTP é cifrada com AES-256-GCM pela `MAIL_ENCRYPTION_KEY` e nunca volta nas respostas da API.
- O segredo do TOTP fica sem cifra no banco: proteja o acesso ao banco e aos backups.

## Transporte

O server não faz TLS. Termine o HTTPS no proxy na frente do client e rode o server com o perfil `prod`. A imagem do client já envia HSTS, CSP e os demais cabeçalhos de segurança.
