# Primeiro acesso

O que fazer depois de subir uma instância nova, em qualquer forma de instalação.

## Entrar como administrador

Na primeira subida, o server cria `admin@webbudget.com.br` com todas as áreas. A senha é a de `ADMIN_DEFAULT_PASSWORD`; sem a variável, o server gera uma aleatória e a escreve **só no log**, na linha `Initial password is ...`. Não existe senha padrão. Troque-a em **Minha conta → Senha**.

O segundo fator (TOTP) é obrigatório, salvo com `TOTP_REQUIRED=false`: o primeiro login pede para cadastrar um aplicativo autenticador lendo o QR code.

## Senha do administrador perdida

O `admin@webbudget.com.br` não tem recuperação de senha por e-mail: o endereço não é seu. Se outro administrador consegue entrar, ele redefine a senha em **Configurações → Usuários**. Senão, apague a conta no banco e reinicie o server, que a recria como na primeira subida, com a senha de `ADMIN_DEFAULT_PASSWORD` ou uma nova no log, e sem TOTP cadastrado. Exigir acesso ao banco é o que torna esse caminho seguro.

Com a [[instalação com Docker|Instalacao com Docker]], a partir da pasta do `compose.yaml`:

```bash
docker compose exec -T postgres psql -U sa_webbudget -d webbudget -v ON_ERROR_STOP=1 <<'SQL'
BEGIN;
DELETE FROM administration.grants WHERE id_user = (SELECT id FROM administration.users WHERE email = 'admin@webbudget.com.br');
DELETE FROM administration.trusted_devices WHERE id_user = (SELECT id FROM administration.users WHERE email = 'admin@webbudget.com.br');
DELETE FROM administration.password_recover_attempts WHERE id_user = (SELECT id FROM administration.users WHERE email = 'admin@webbudget.com.br');
DELETE FROM administration.account_activation_attempt WHERE id_user = (SELECT id FROM administration.users WHERE email = 'admin@webbudget.com.br');
DELETE FROM administration.users WHERE email = 'admin@webbudget.com.br';
COMMIT;
SQL
docker compose restart server
```

Se o usuário ou o banco do Postgres não forem os padrões, troque o `-U` e o `-d`. Em outro PostgreSQL, rode o mesmo SQL com o `psql` e a URL do banco.

## Configurar o e-mail

Salve o servidor SMTP e ligue o envio em **Configurações → E-mail** ([[E-mail]]).

## Carregar o cadastro inicial (opcional)

Uma instância nova não tem centros de custo nem classificações. O `sample-data/` do monorepo traz um ponto de partida: 14 centros de custo pela regra 50/30/20 e 41 classificações de receita e despesa, editáveis no app como qualquer cadastro. Carregue **uma vez**, antes do primeiro lançamento: o script não é idempotente e uma segunda execução falha sem gravar nada.

Com a [[instalação com Docker|Instalacao com Docker]] ou o ambiente de [[Desenvolvimento local]], a partir de um clone do monorepo (o script usa o container `webbudget-postgres`):

```bash
./sample-data/load-sample-data.sh     # no PowerShell: ./sample-data/load-sample-data.ps1
```

Se o container, o banco ou o usuário do Postgres não forem os padrões, informe `--container`, `--db` e `--user`.

Em qualquer outro PostgreSQL, como o do [[Railway|Instalacao no Railway]], rode o SQL com o `psql` e a URL pública do banco:

```bash
psql "<url-do-banco>" -f sample-data/sample-data.sql
```

## Convidar outras pessoas

Em **Configurações → Usuários**, crie a conta e escolha as áreas. Com o e-mail configurado, a pessoa também pode se cadastrar sozinha, e você aprova a conta depois. As roles estão na [[Visão geral|Visao geral]].
