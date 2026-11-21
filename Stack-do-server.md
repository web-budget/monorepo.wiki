# Stack do server

O `server/` é a API do webBudget. As versões abaixo vêm do `server/build.gradle.kts`. A visão de conjunto está em [[Arquitetura]].

## Linguagem e build

- **Kotlin 2.4** (`jvm` e `plugin.spring`) sobre **Java 25**, com `-Xjsr305=strict`. O toolchain é o 25.
- **Gradle** pelo wrapper (`gradlew` e `gradlew.bat`), que baixa a versão certa na primeira execução. Nada de Gradle instalado.
- Pacote raiz `br.com.webbudget.server`. O artefato é um único JAR executável (`./gradlew bootJar`).

## Framework

- **Spring Boot 4.1** com os starters `webmvc` (servlet, não WebFlux), `jooq`, `liquibase`, `security`, `validation`, `actuator`, `mail` e `oauth2-client` (só para o login com Google).
- **Threads virtuais** ligadas.
- **Thymeleaf** só para renderizar os e-mails (sem o starter, só o `thymeleaf-spring6`), com um motor próprio.
- **Jackson 3** com o módulo Kotlin.
- **Actuator** expõe apenas `health` e `info`, em modo somente leitura.

## Banco de dados

- **PostgreSQL 18**. O `server/compose.yaml` sobe um `postgres:18-alpine` para desenvolvimento, e os testes e a geração do jOOQ usam o mesmo, pelo Testcontainers.
- **Liquibase** cria e atualiza o schema na subida, em três schemas: `administration`, `registration` e `financial`. Os changelogs ficam em `src/main/resources/db/changelog/changes/<ano>/<mês>/` e **nunca se editam depois de integrados**: toda mudança é um arquivo novo, incluído no fim do master.
- **jOOQ 3.21** com o plugin `jooq-codegen-gradle`: as classes Kotlin das tabelas são geradas a cada compilação, a partir dos changelogs, num PostgreSQL descartável. Por isso **compilar o server exige o Docker ligado**. O resultado vai para `build/generated-sources/jooq/main` e não entra no git. Enquanto os changelogs não mudam, a geração é pulada.

## Segurança e e-mail

- **Spring Security** com sessão no servidor e CSRF ligado ([[Modelo de segurança|Modelo de seguranca]]). Senhas com BCrypt.
- **TOTP**: `dev.samstevens.totp` e ZXing (QR code).
- **E-mail**: Spring Mail e Thymeleaf ([[E-mail]]).

## Testes e cobertura

- **JUnit 5**, com `maxParallelForks = 4`.
- Os testes de integração rodam contra um PostgreSQL real (**Testcontainers**), sem MockK nem outro framework de mock. Todos estendem uma base que sobe a aplicação de verdade numa porta aleatória e entra como administrador.
- **GreenMail** recebe os e-mails dos testes, e o `RestTestClient` chama a API com a cadeia do Spring Security inteira.
- **Kover 0.9** mede a cobertura e o `koverVerify` impõe os pisos: **99% de linhas, 99% de instruções e 91% de ramos**. Os pisos só sobem, nunca descem. O código gerado do jOOQ fica fora da medição.

## Convenções

Nomes completos (nada de abreviações), controllers sempre devolvem `ResponseEntity<T>`, todo `@Service` é `@Transactional(readOnly = true)` e código não leva comentários. A lista completa está no [`server/CLAUDE.md`](https://github.com/web-budget/monorepo/blob/main/server/CLAUDE.md). Para rodar e testar, veja [[Desenvolvimento local]].
