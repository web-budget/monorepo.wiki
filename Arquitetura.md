# Arquitetura

O webBudget é um monorepo com dois projetos construídos de forma independente:

- **`server/`**: uma API REST em Kotlin, Spring Boot 4 e Java 25. Veja [[Stack do server]].
- **`client/`**: uma aplicação de página única em Vue 3 e TypeScript. Veja [[Stack do client]].

O único estado do sistema é o **PostgreSQL 18**. O webBudget roda em containers a partir das imagens publicadas no `ghcr.io` ([[Instalação com Docker|Instalacao com Docker]]) ou compilado do código ([[Compilar a partir do código-fonte|Compilar do codigo fonte]]).

```
┌─────────┐        ┌───────────────────┐  /private  ┌───────────────┐  JDBC  ┌───────────────┐
│ browser │ ─────► │ client            │ ─────────► │ server        │ ─────► │ PostgreSQL 18 │
│         │        │ Vite (dev: 8086)  │   proxy    │ Spring (8085) │        └───────────────┘
└─────────┘        │ ou arquivos dist/ │            └───────┬───────┘
                   └───────────────────┘                    │ SMTP
                                                    ┌───────▼───────┐
                                                    │ MailDev (dev) │
                                                    └───────────────┘
```

## Uma origem só

O navegador fala apenas com o servidor web do client. Ele entrega a aplicação, devolve o `index.html` para as rotas do front e encaminha tudo o que começa com `/private` para o server. Em desenvolvimento, quem faz isso é o Vite (porta 8086, com proxy para a 8085); na instalação com Docker, é o nginx da imagem do client ([[Instalação com Docker|Instalacao com Docker]]); compilando à mão, é o servidor web de sua escolha ([[Compilar a partir do código-fonte|Compilar do codigo fonte]]).

Como a aplicação e a API compartilham a origem, não há CORS, o client não conhece a URL da API e não guarda token: a sessão é um cookie do navegador que o client nunca lê.

## Forma da API

- Todo controller sai sob `/private/{versão}` (hoje `/private/v1/...`).
- Listagens são paginadas (`content` e `page { size, number, totalElements, totalPages }`), com ordem padrão pela data de criação, do mais novo ao mais velho.
- Erros são `ProblemDetail` (RFC 7807), com o código de máquina na propriedade `error` e o contexto em `parameters`.
- A autenticação é por **sessão no servidor** e o CSRF fica ligado ([[Modelo de segurança|Modelo de seguranca]]).

## As três camadas do server

O código vive em `br.com.webbudget.server`, dividido em três camadas, e todo código novo entra numa delas:

| Pacote | O que fica nele |
|---|---|
| `application/` | Controllers, payloads (requisição e resposta) e mappers. Nenhuma regra de negócio. |
| `domain/` | Serviços, entidades, validadores, exceções e e-mails. Todas as regras de negócio. |
| `infrastructure/` | Configuração do Spring, repositórios e utilitários, usada pelas outras duas. |

Dentro de cada camada, o código se divide pelas áreas do sistema, que também são os schemas do banco: `administration`, `registration` e `financial`.

Algumas decisões que moldam o código:

- **Regras de negócio são validadores.** Cada regra é um `@Component` que implementa o validador da entidade e declara em que operações roda (`@OnCreateValidation`, `@OnUpdateValidation`, `@OnDeleteValidation`). Uma regra nova é um validador novo, não um `if` a mais no serviço.
- **Persistência com jOOQ.** Não há JPA nem camada ORM: os repositórios usam o `DSLContext` sobre as classes geradas das tabelas, as entidades são classes Kotlin simples e as atualizações usam controle otimista por `version`.
- **Liquibase** cria e atualiza o schema na subida da aplicação, sem passo manual. As classes do jOOQ são geradas a cada compilação a partir dos changelogs.
- **E-mails por evento.** Os serviços publicam um evento, e o e-mail só sai depois que a transação é confirmada.

## O client

Vue 3 com `<script setup>` e TypeScript, rotas por seção (Dashboards, Financeiro, Cadastros e Configurações), stores Pinia, formulários com vee-validate e Zod, componentes shadcn-vue e textos pelo vue-i18n. Só a pasta `src/api/` usa o axios. Esconder um botão ou redirecionar uma rota é experiência de uso, não controle de acesso: o server confere cada permissão em cada requisição.

## Layout do repositório

| Caminho | O que é |
|---|---|
| `server/` | A API ([[Stack do server]]) |
| `client/` | A interface web ([[Stack do client]]) |
| `server/compose.yaml` | PostgreSQL e MailDev para desenvolvimento ([[Desenvolvimento local]]) |
| `.github/workflows/` | CI, CodeQL e release ([[Pipeline de CI]]) |
| `CLAUDE.md`, `server/CLAUDE.md`, `client/CLAUDE.md` | As convenções de cada parte ([[Contribuindo]]) |
