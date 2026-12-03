# Perfis do Spring

Além do `application.yaml`, que vale para todos, há um arquivo de configuração por perfil. As variáveis de cada um estão em [[Variáveis de ambiente|Variaveis de ambiente]].

| Perfil | Arquivo | O que muda |
|---|---|---|
| `dev` | `application-dev.yaml` | log `debug` para `br.com.webbudget` e `web-budget.security.totp.required: false`, então o login não pede TOTP. |
| `prod` | `application-prod.yaml` | `server.forward-headers-strategy: native` e `server.tomcat.remoteip.remote-ip-header` (`REMOTE_IP_HEADER`, padrão `X-Real-IP`), para o Tomcat enxergar o https e o endereço real atrás de um proxy. O TOTP continua obrigatório. |
| `railway` | `application-railway.yaml` | Usado junto com o `prod` na demo do Railway (`SPRING_PROFILES_ACTIVE=prod,railway`; o `railway` vem depois e sobrepõe o `prod`). Liga o modo demonstração (`web-budget.demo-mode.enabled`), desliga o TOTP obrigatório, escuta em IPv6 (`server.address: '::'`, a rede privada do Railway é IPv6), ajusta o Hikari para o Postgres do Railway e lê o endereço do visitante pelo `X-Forwarded-For`. |
| `test` | `src/test/resources/application-test.yaml` | Limites de tentativa em 1000, `totp.required: false` e log `debug`. Só os testes o ativam. |

## Como o perfil é escolhido

- **`./gradlew bootRun`** ativa o `dev` por padrão, mas só quando `SPRING_PROFILES_ACTIVE` não existe no ambiente. Para subir com outro perfil, defina a variável ou passe o argumento (que vence a variável):

```bash
SPRING_PROFILES_ACTIVE=prod ./gradlew bootRun
./gradlew bootRun --args='--spring.profiles.active=prod'
```

- **`java -jar`** não ativa perfil nenhum por padrão. Como o TOTP vem ligado fora do `dev`, o primeiro acesso pede o cadastro de um aplicativo autenticador, a menos que você informe `TOTP_REQUIRED=false`. Para uma instalação atrás de um proxy, ative o `prod` com `SPRING_PROFILES_ACTIVE=prod` ou `--spring.profiles.active=prod`.
- **Testes e `build`** não são afetados pelo `dev`: o perfil `test` é ativado só pelos testes.

## Quando usar o `prod`

Use o `prod` atrás de um servidor web que termina o HTTPS e repassa o endereço do cliente. Ele faz o Tomcat marcar o cookie de sessão como `Secure` e usar o endereço real nos limites de tentativa. Com `REMOTE_IP_HEADER`, aponte para o cabeçalho que o seu proxy preenche com o endereço do cliente. Se o proxy só acrescenta ao `X-Forwarded-For`, aponte `REMOTE_IP_HEADER` para um cabeçalho que ele não envia e use `CLIENT_IP_TRUSTED_PROXY_COUNT` com o número de proxies, e nunca os dois mecanismos juntos para a mesma cadeia ([[Modelo de segurança|Modelo de seguranca]]). O Tomcat só confia em proxies de rede privada por padrão.

## Quando usar o `railway`

Só na [[demonstração|Demonstracao]] hospedada no Railway, sempre junto com o `prod`. O server fica atrás do proxy de borda do Railway e do nginx do client, que repassa o `X-Forwarded-For` com o endereço do visitante seguido do da borda. O perfil tira o Tomcat dessa cadeia (`server.tomcat.remoteip.remote-ip-header` aponta para um cabeçalho que ninguém envia) e conta os dois proxies, o nginx e a borda, em `CLIENT_IP_TRUSTED_PROXY_COUNT` (padrão `2` neste perfil), então o limite de tentativas vale por visitante e um endereço que o visitante ponha no início do `X-Forwarded-For` não o troca. Se o Railway mudar o número de saltos, ajuste a variável.
