# webBudget

O webBudget é um sistema livre e de código aberto para controle de finanças pessoais: carteiras, cartões, centros de custo, classificações, períodos financeiros e os movimentos do dia a dia, com usuários e permissões por área. A interface está em português do Brasil e em inglês.

- **Site:** https://webbudget.com.br/
- **Demonstração:** https://demo.webbudget.com.br (veja [[Demonstração|Demonstracao]])
- **Código e issues:** https://github.com/web-budget/monorepo
- **Versão 3:** continua no repositório https://github.com/arthurgregorio/web-budget

Cada versão é uma release do GitHub, com imagens Docker no `ghcr.io`. Veja [[Instalação com Docker|Instalacao com Docker]] e [[Lançamentos|Lancamentos]].

## Onde encontrar cada coisa

**Começando**
- [[Visão geral e funcionalidades|Visao geral e funcionalidades]]: o que o sistema faz hoje.
- [[Demonstração|Demonstracao]]: experimentar sem instalar.

**Tecnologia e desenho** (como o projeto é construído e por quê)
- [[Arquitetura]]
- [[Stack do server]]
- [[Stack do client]]
- [[Modelo de segurança|Modelo de seguranca]]

**Compilar e rodar**
- [[Instalação com Docker|Instalacao com Docker]]: instalar uma versão publicada, com as imagens do `ghcr.io`.
- [[Compilar a partir do código-fonte|Compilar do codigo fonte]]: rodar a `main` ainda não lançada.
- [[Desenvolvimento local]]: mexer no código.
- [[Sample data]]: o cadastro inicial de centros de custo e classificações.
- [[Pipeline de CI]]: as verificações de um PR.

**Configuração**
- [[Variáveis de ambiente|Variaveis de ambiente]]
- [[Perfis do Spring]]
- [[Login com Google]]
- [[E-mail]]

**Projeto**
- [[Lançamentos|Lancamentos]]: como as versões saem.
- [[Contribuindo]]: como o trabalho é organizado.

## Acompanhe o desenvolvimento

Todo trabalho começa numa [issue](https://github.com/web-budget/monorepo/issues), agrupada em [milestones](https://github.com/web-budget/monorepo/milestones) e acompanhada no [Project do webBudget](https://github.com/orgs/web-budget/projects/7). Veja [[Contribuindo]] para saber como issues, branches e PRs se encaixam.

## Licença

O webBudget é distribuído sob a [Licença Apache 2.0](https://github.com/web-budget/monorepo/blob/main/LICENSE).
