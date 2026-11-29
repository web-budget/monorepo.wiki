# Modelo de segurança

Como as pessoas entram, o que alcançam e o que protege o login. Os valores que podem ser ajustados estão em [[Variáveis de ambiente|Variaveis de ambiente]].

## Contas

- **Administrador inicial.** Na primeira subida, o server cria `admin@webbudget.com.br`, aprovado e com todas as áreas. A senha vem de `ADMIN_DEFAULT_PASSWORD`; sem a variável, o server gera uma senha aleatória que aparece **só no log** (`Initial password is ...`). Não existe senha padrão fixa. Troque-a no primeiro acesso.
- **Auto-cadastro.** Qualquer pessoa pode se cadastrar com nome, e-mail e senha. A conta nasce `PENDING`, inativa e sem áreas, e o e-mail de ativação é enviado. O cadastro responde igual mesmo quando o e-mail já existe, para não revelar quem tem conta.
- **Ativar não aprova.** Depois da ativação por e-mail, a conta continua `PENDING` até um administrador aprová-la, escolhendo as áreas. Os administradores são avisados por e-mail **quando a conta é ativada**, não no cadastro. Uma conta `PENDING` entra, mas só enxerga a própria sessão: as demais rotas respondem `403`.
- **Status:** `PENDING`, `APPROVED` e `BLOCKED`. Aprovar vale só de `PENDING` para `APPROVED`, bloquear só de `APPROVED` para `BLOCKED` e desbloquear só de `BLOCKED` para `APPROVED`. Bloquear derruba as sessões abertas da conta.
- **Roles por área:** `DASHBOARDS`, `FINANCIAL`, `REGISTRATION` e `ADMINISTRATION`. Os dados são compartilhados: as roles decidem quem vê ou muda o quê, e as consultas não filtram por usuário.
- **O administrador não age sobre a própria conta.** Aprovar, bloquear, redefinir a senha, resetar o TOTP, remover, trocar as áreas ou desativar a própria conta respondem `400`, para o último administrador não se trancar para fora.

## Sessão

A autenticação é por **sessão no servidor**, guardada na memória do Tomcat: reiniciar o server derruba todas as sessões. Não há JWT nem CORS.

- O cookie é o `JSESSIONID`, com `HttpOnly`, `SameSite=Lax` e timeout de 60 minutos. O `Secure` é posto quando a requisição chega por https. O id da sessão é trocado a cada login.
- O client também encerra a sessão depois de 60 minutos sem resposta do server, e o usuário volta à página em que estava ao entrar de novo.
- **A role é conferida no banco a cada chamada.** A sessão guarda só uma foto do login; toda rota de negócio relê o usuário e suas roles. Uma conta bloqueada, removida, desativada ou com a senha trocada perde a sessão na próxima requisição (`401 session-revoked`), e uma role removida deixa de valer na hora.
- **CSRF ligado.** Toda requisição que não é leitura precisa do header `X-XSRF-TOKEN` igual ao cookie `XSRF-TOKEN`, até as anônimas (como o login). Sem ele a resposta é `403`. O client faz isso sozinho.
- Senha errada e e-mail desconhecido respondem o mesmo `401`, com o mesmo custo de tempo.

## Verificação em dois fatores (TOTP)

O TOTP é **obrigatório por padrão** (`TOTP_REQUIRED=true`; o perfil `dev` o desliga, veja [[Perfis do Spring]]). Ele usa um aplicativo autenticador (códigos de 6 dígitos a cada 30 segundos). No primeiro login depois de ligado, a pessoa lê um QR code e confirma o primeiro código; nos seguintes, o login pede o código. Um administrador pode resetar o TOTP de um usuário, que então cadastra de novo e recebe um aviso por e-mail.

**Dispositivos confiáveis.** Depois de um código certo, a pessoa pode confiar no dispositivo, e o TOTP deixa de ser pedido ali por `TRUSTED_DEVICE_EXPIRY` (30 dias por padrão). O servidor guarda só o hash (SHA-256) do token, o cookie é `HttpOnly` e vale só para o dono. Cada usuário vê e revoga os seus dispositivos em **Minha conta**, na aba **Segurança**.

## Limite de tentativas

Cinco contadores protegem o login, a troca de senha e o cadastro, com bloqueio progressivo (cada novo bloqueio dobra a duração, até 32 vezes a base). Os bloqueios respondem `429`:

| Limitador | Chave | Padrão |
|---|---|---|
| Senha | e-mail e endereço do cliente | 5 falhas, depois 60 s |
| Código TOTP | e-mail e endereço do cliente | 5 falhas, depois 60 s |
| Troca de senha | a conta logada | 5 falhas da senha atual, depois 60 s |
| Endereço | só o endereço do cliente | 20 falhas em 15 min, depois 60 s |
| Cadastro | só o endereço do cliente | 10 tentativas em 1 h, depois 15 min |

Chavear senha e TOTP por e-mail **e** endereço faz o atacante bloquear só o próprio endereço, nunca o dono da conta. O limitador por endereço soma toda falha, inclusive de e-mails desconhecidos. Os contadores ficam na memória e somem ao reiniciar.

**Endereço atrás de proxy.** Com `CLIENT_IP_TRUSTED_PROXY_COUNT=0` (padrão), o endereço é o da conexão e o `X-Forwarded-For` é ignorado, porque o cliente o forja. Com um servidor web na frente, informe quantos proxies confiáveis existem; o perfil `prod` também lê o endereço real do cabeçalho `X-Real-IP` (`REMOTE_IP_HEADER`). Configure um só dos dois mecanismos para a mesma cadeia. Sem isso, todos os acessos parecem vir do proxy e se bloqueiam juntos.

## Login com Google

Opcional. Quem entra pela primeira vez com o Google cria uma conta `PENDING` ativa, sem senha e sem áreas, como no auto-cadastro. Se o e-mail do Google já é de uma conta local, a pessoa confirma a senha dessa conta para vincular as duas, e a conta passa a entrar só pelo Google. Veja [[Login com Google]].

## Segredos no banco

- Senhas ficam com **BCrypt** (força 11). O limite de 72 bytes é o do BCrypt.
- O **segredo do TOTP fica em texto puro** em `administration.users.totp_secret`; cifrá-lo em repouso é um trabalho futuro.
- A **senha do SMTP** fica cifrada com **AES-256-GCM**, com a chave de `MAIL_ENCRYPTION_KEY`, e nunca volta nas respostas da API ([[E-mail]]).
- O token de vínculo do Google fica só na memória, por 10 minutos.

## Transporte

O server não termina TLS: numa instalação real, termine o HTTPS no servidor web que entrega o client, e os cabeçalhos de segurança da página (como CSP e HSTS) ficam por conta dele. Use o perfil `prod`, para o server enxergar o https e o endereço real que o proxy repassa ([[Perfis do Spring]]).
