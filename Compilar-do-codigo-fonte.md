# Compilar a partir do código-fonte

Para rodar código que ainda não saiu numa release, ou uma versão com as suas alterações. Para uma versão publicada, use as imagens prontas: [[Instalação com Docker|Instalacao com Docker]].

## Com Docker

A pasta `build-from-source/` do [web-budget/docker](https://github.com/web-budget/docker) baixa o monorepo, constrói as imagens `webbudget/server` e `webbudget/client` na sua máquina e sobe tudo com um compose igual ao da instalação. Precisa de Git, Docker ligado e JDK 25. As variáveis da instalação (como a `MAIL_ENCRYPTION_KEY`) vão no `build-from-source/.env`, copiado do `example.env` da pasta.

```bash
git clone https://github.com/web-budget/docker.git
cd docker
./build-from-source/build.sh        # no PowerShell: ./build-from-source/build.ps1
cd build-from-source
docker compose up -d
```

Se a política de execução do Windows PowerShell bloquear o script, rode `powershell -ExecutionPolicy Bypass -File ./build-from-source/build.ps1`.

Duas variáveis, no ambiente ou no `build-from-source/.env`, escolhem o código:

- `WEBBUDGET_REF`: a branch ou tag do monorepo a baixar (`main` por padrão).
- `WEBBUDGET_SOURCE`: o caminho de um clone local; com ela, nada é baixado e as suas mudanças entram como estão.

```bash
WEBBUDGET_SOURCE=~/monorepo ./build-from-source/build.sh
```

Os containers têm os mesmos nomes da instalação com imagens publicadas: não suba as duas no mesmo Docker.

## Sem Docker

Com os pré-requisitos de [[Desenvolvimento local]], gere os dois artefatos a partir de um clone do monorepo:

```bash
(cd server && ./gradlew bootJar)
(cd client && pnpm install --frozen-lockfile && VITE_APP_VERSION=minha-versao pnpm build)
```

O server sai em `server/build/libs/server.jar` e o client em `client/dist/`.

`VITE_APP_VERSION` é o nome que aparece no menu lateral; sem ela, aparece `dev`.

Para rodar:

- **Banco:** um PostgreSQL 18 vazio. O server cria o schema.
- **Server:** `java -jar server.jar`, com o banco e as demais configurações nas [[Variáveis de ambiente|Variaveis de ambiente]]. Atrás de um proxy, use o perfil `prod`.
- **Client:** qualquer servidor web com o `dist/` como raiz, que encaminhe `/private` para a porta do server e responda `index.html` para as demais rotas. O `client/nginx.conf.template` é um exemplo pronto.
