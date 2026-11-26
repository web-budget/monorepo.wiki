# Visão geral e funcionalidades

O que o webBudget v4 faz hoje. A versão 4 está em fase `alpha` e ainda está sendo portada da v3: o que não aparece aqui ainda não existe no código.

## Financeiro

Seção **Financeiro** (exige a área `FINANCIAL`). Tudo o que se lança pertence a um **período financeiro** aberto.

### Movimentos

Receitas e despesas de um período, com nome, valor, vencimento (vazio vale hoje), centro de custo e classificação (só de receita ou só de despesa, conforme o tipo). A lista filtra por período, tipo, centro de custo, classificação e "só vencidos", busca por nome, centro de custo ou classificação, e mostra um resumo do período: recebido, pago, resultado e a pagar.

- **Pagar ou receber** movimenta uma carteira, com data e desconto opcionais, e uma despesa também pode ser paga no **cartão**, entrando na fatura aberta do período. Dá para lançar o movimento já pago. Cada pagamento em carteira gera uma linha no extrato.
- **Desfazer pagamento** estorna a linha do extrato e devolve o movimento para "em aberto". Um movimento pago não se edita nem se exclui.
- Um movimento em aberto pode mudar de período no fechamento (veja abaixo).

### Extrato e transferências

- O **extrato** mostra as mudanças de saldo de cada carteira, com saldo anterior e saldo atual de cada linha, a operação de origem (receita, despesa, estorno, ajuste, transferência ou pagamento de fatura) e um atalho para abrir a origem. Filtra por datas, período financeiro, operação e faixa de valor.
- **Ajustar saldo** corrige o saldo de uma carteira com um crédito ou um débito. O ajuste não entra no resultado do período.
- **Transferências** movem dinheiro entre duas carteiras e também não mudam o resultado. Uma transferência pode ser **devolvida**, o que gera uma transferência de volta, e uma devolução não se devolve.

### Recorrentes e parcelas

Um **recorrente** é um modelo que lança movimentos ou compras de cartão a cada período:

- valor **fixo** ou **variável**, e duração **indeterminada** ou em **parcelas**;
- lançamento **automático** (acontece quando o período é criado) ou **manual**, pelo **lançamento em lote**, que escolhe vários recorrentes de uma vez;
- **reajuste de valor**, que vale a partir do próximo lançamento, com um motivo opcional;
- **lançar no período**, para criar lançamentos a mais no mesmo período.

Cada recorrente lança uma vez por período no lote e no automático. Uma compra parcelada no cartão vira um recorrente, e os movimentos e as compras lançados por ele ganham selos de parcela e de recorrente. Só se exclui um recorrente que ainda não lançou nada.

### Cartões e faturas

Os cartões são só de crédito. Ao criar um período, cada cartão ativo ganha uma **fatura aberta**.

- **Compras no cartão**, avulsas ou parceladas, entram na fatura aberta do período escolhido. Só se edita ou se exclui uma compra enquanto a fatura e o período estão abertos.
- **Fechar a fatura** gera um **pagamento de fatura**, que é um movimento em aberto com a carteira sugerida para pagar. Pagá-lo tira o dinheiro da carteira. **Excluir o pagamento** reabre a fatura.
- A lista de faturas filtra por período, cartão e situação (abertas, fechadas ou pagas).

### Períodos financeiros

Um período tem nome, datas de início e fim, e metas opcionais de receita e de despesa. As datas não se sobrepõem. Ao criar um período, os recorrentes automáticos são lançados e as faturas abertas dos cartões são criadas. Um período que passou da data final continua aberto, aceita lançamentos e aparece como **expirado**. Só se edita (nome e metas) ou se exclui um período aberto.

### Fechamento e resultados

O **fechamento** mostra o que falta para encerrar um período:

- as **pendências**, isto é, os movimentos em aberto, que se **pagam** ou se **movem** para outro período aberto;
- as **faturas**, já que uma fatura aberta com compras impede o fechamento (uma fatura sem compras fecha sozinha com valor zero).

Ao **fechar o período**, o resultado é gravado: receitas pagas menos despesas pagas (os pagamentos de fatura pagos contam como despesa), e o acumulado com os períodos anteriores. O período fica congelado: movimentos, compras e faturas não mudam mais. **Reabrir** só vale para o último período encerrado, apaga o resultado e descongela o período.

## Dashboards

Seção **Dashboards** (exige a área `DASHBOARDS`). Hoje existe um painel, o **Fluxo financeiro**: as receitas e as despesas pagas de cada período de um ano escolhido, num gráfico e numa tabela, com os totais do ano e o resultado de cada período. Os períodos encerrados mostram o resultado gravado, e os abertos aparecem como **provisórios**.

## Cadastros

Seção **Cadastros** (exige a área `REGISTRATION`). Cada cadastro tem lista paginada com busca e abas de situação, formulário de criação e edição e tela de detalhe, e a exclusão sempre pede confirmação:

- **Carteiras**
- **Cartões** (de crédito)
- **Centros de custo**, em hierarquia, com o nome completo (pai e filho)
- **Classificações**, de receita e de despesa

Toda listagem aceita ordenar pelo nome. Por padrão ela abre pela data de criação, do mais novo para o mais velho, e algumas telas abrem em outra ordem: os centros de custo pelo nome completo, os movimentos pelo vencimento e os períodos pelo início.

## Usuários e permissões

Seção **Configurações** (exige a área `ADMINISTRATION`). O administrador:

- cria contas (com ou sem e-mail de ativação) e edita nome, idioma e áreas de acesso;
- **aprova** contas que se cadastraram sozinhas, escolhendo as áreas na hora, e **bloqueia** ou **desbloqueia** contas aprovadas;
- redefine a senha e **reseta o TOTP** de um usuário;
- remove usuários.

As permissões são **por área**, uma role para cada: `DASHBOARDS`, `FINANCIAL`, `REGISTRATION` e `ADMINISTRATION` (na interface, Dashboards, Financeiro, Cadastros e Configurações). Os dados são compartilhados entre todos os usuários, e as roles decidem quem vê ou muda o quê. Detalhes em [[Modelo de segurança|Modelo de seguranca]].

## Conta e acesso

- **Auto-cadastro** com ativação por e-mail. Uma conta ativada continua `PENDING` até um administrador aprová-la.
- **Recuperação de senha** por e-mail.
- **Verificação em dois fatores (TOTP)** com aplicativo autenticador, obrigatória por padrão, e **dispositivos confiáveis** que dispensam o código por 30 dias.
- **Login com Google**, opcional e desligado por padrão ([[Login com Google]]).
- **Logout por inatividade** depois de 30 minutos.
- **Minha conta**, no menu do usuário: cada pessoa troca o próprio nome, o idioma e a senha (que encerra as outras sessões), vê e revoga os dispositivos confiáveis e liga ou desliga os avisos de vencimento.

## E-mails

O sistema envia e-mails de ativação, recuperação de senha, aprovação, bloqueio e desbloqueio de conta, aviso de conta pendente para os administradores e avisos de segurança (senha alterada, TOTP resetado, conta Google vinculada), no idioma de cada usuário. Também envia os **avisos de vencimento**: um e-mail por dia, só quando algum movimento em aberto vence naquele dia, e toda sexta um resumo dos vencimentos da semana seguinte. Eles vão para quem tem a área `FINANCIAL` e não desligou os avisos em Minha conta. Veja [[E-mail]].

## Idioma e aparência

A interface fala **português do Brasil** e **inglês**. O idioma é uma preferência do perfil e também vale para os e-mails. O tema é claro, escuro ou o do sistema, no estilo visual "Caderno verde". O dinheiro é sempre em reais.

## O que ainda não existe

Está no milestone [v4.0.0-alpha3](https://github.com/web-budget/monorepo/milestone/3) e ainda não foi feito (todas as issues abaixo estão abertas):

- **Importações de fatura e de extrato em OFX** ([#160](https://github.com/web-budget/monorepo/issues/160)). A tela de importar fatura existe, mas o envio do arquivo está desligado: o server ainda não lê OFX nem CSV.
- **Despesas extraordinárias** ([#332](https://github.com/web-budget/monorepo/issues/332)).
- **Reembolsos e despesas compartilhadas** ([#333](https://github.com/web-budget/monorepo/issues/333)).
- **Conciliação de carteira** ([#335](https://github.com/web-budget/monorepo/issues/335)).
- **Cadastro inicial** ([#336](https://github.com/web-budget/monorepo/issues/336)).
- **Dashboards de saúde financeira** ([#337](https://github.com/web-budget/monorepo/issues/337)). Por enquanto só existe o Fluxo financeiro.
- **Compartimentos de carteira** ([#345](https://github.com/web-budget/monorepo/issues/345)).
- **Integrações.** O item aparece em Configurações, mas ainda não leva a nenhuma tela.

**Investimentos não são portados** para a v4: eles vivem no [InvestLog](https://investlog.com.br/). Uma carteira do tipo investimento no webBudget é só uma carteira comum.
