# Arquitetura

O webBudget é um monorepo com dois projetos independentes e um banco:

```
navegador ──► client (nginx ou Vite) ──/private──► server (Spring, 8085) ──► PostgreSQL 18
                                                         └──► SMTP
```

## Uma origem só

O navegador fala só com o servidor web do client. Ele entrega a aplicação, devolve o `index.html` para as rotas do front e encaminha tudo o que começa com `/private` para o server. Por isso não há CORS, o client não conhece a URL da API e não guarda token: a sessão é um cookie que o client nunca lê. Na imagem Docker, quem faz isso é o nginx do client; em desenvolvimento, o Vite.

O único estado é o PostgreSQL. O schema é criado e atualizado pelo Liquibase na subida do server, sem passo manual.

## Server

API REST em **Kotlin** sobre **Java 25** e **Spring Boot 4**, com Spring Security (sessão no servidor e CSRF), **jOOQ** (sem JPA) e **Liquibase**. Os e-mails usam Thymeleaf. Os testes rodam contra um PostgreSQL real pelo Testcontainers.

O código em `br.com.webbudget.server` tem três camadas, e cada uma se divide pelas áreas do sistema (`administration`, `registration` e `financial`, que também são os schemas do banco):

| Pacote | O que fica nele |
|---|---|
| `application/` | controllers, payloads e mappers, sem regra de negócio |
| `domain/` | serviços, entidades, validadores e e-mails: todas as regras |
| `infrastructure/` | configuração do Spring, repositórios e utilitários |

Decisões que moldam o código:

- **Regras de negócio são validadores.** Cada regra é um componente que declara em que operação roda (criar, atualizar, excluir). Regra nova é validador novo, não um `if` no serviço.
- **jOOQ gerado do schema.** As classes das tabelas são geradas a cada compilação a partir dos changelogs, num PostgreSQL descartável: compilar o server exige o Docker ligado.
- **E-mails por evento.** Os serviços publicam um evento, e o e-mail só sai depois que a transação é confirmada.
- **API** sob `/private/v1`, listas paginadas e erros como `ProblemDetail` (RFC 7807).

## Client

SPA em **Vue 3** com **TypeScript**, Vite, Pinia, Vue Router, vee-validate com Zod, vue-i18n (português e inglês), Chart.js, componentes **shadcn-vue** e Tailwind 4. Só a pasta `src/api/` faz chamadas HTTP. Esconder um botão é experiência de uso, não controle de acesso: o server confere a permissão em cada requisição.

## Repositório

| Caminho | O que é |
|---|---|
| `server/` | a API, com `compose.yaml` do PostgreSQL e do MailDev para desenvolvimento |
| `client/` | a interface, com o `Dockerfile` e o template do nginx da imagem |
| `sample-data/` | o cadastro inicial ([[Primeiro acesso]]) |
| `.github/workflows/` | CI, análise de código e publicação das imagens |
| `CLAUDE.md`, `server/CLAUDE.md`, `client/CLAUDE.md` | as convenções de cada parte ([[Contribuindo]]) |

Repositórios relacionados: [web-budget/docker](https://github.com/web-budget/docker) (instalação com Docker Compose) e [web-budget/site](https://github.com/web-budget/site) (o site).
