# Visão geral e funcionalidades

O que o webBudget v4 faz hoje, na `main`. O que não aparece aqui ainda não existe no código.

## Financeiro

Seção **Financeiro** (exige a área `FINANCIAL`). Tudo o que se lança pertence a um **período financeiro** aberto.

### Movimentos

Receitas e despesas de um período, com nome, valor, vencimento (vazio vale hoje), centro de custo e classificação (só de receita ou só de despesa, conforme o tipo). A lista filtra por período, tipo, centro de custo, classificação e "só vencidos", busca por nome, centro de custo ou classificação, e mostra um resumo do período: recebido, pago, resultado e a pagar. Os campos de centro de custo e de classificação são seletores com busca.

- **Pagar ou receber** movimenta uma carteira, com data e desconto opcionais, e uma despesa também pode ser paga no **cartão**, entrando na fatura aberta do período. Dá para lançar o movimento já pago. Cada pagamento em carteira gera uma linha no extrato.
- **Desfazer pagamento** estorna a linha do extrato e devolve o movimento para "em aberto". Um movimento pago não se edita nem se exclui.
- Um movimento em aberto pode mudar de período no fechamento (veja abaixo).

### Extrato, conciliação e transferências

- O **extrato** mostra as mudanças de saldo de cada carteira, com saldo anterior e saldo atual de cada linha, a operação de origem (receita, despesa, estorno, ajuste, transferência, pagamento de fatura ou cofrinho) e um atalho para abrir a origem. Filtra por datas, período financeiro, operação e faixa de valor.
- **Conciliar** é a única forma de ajustar o saldo de uma carteira: informa-se o saldo que o banco mostra agora, o sistema calcula a diferença e, se houver, pede o motivo e lança o ajuste. A conciliação compara o **total** da carteira (saldo livre mais cofrinhos), o ajuste vai para o saldo livre e não entra no resultado do período. Toda conciliação fica registrada: a última aparece no detalhe da carteira, junto com o histórico, e a linha do ajuste no extrato tem o motivo como nome e leva à conciliação.
- **Transferências** movem dinheiro entre duas carteiras e também não mudam o resultado. Uma transferência pode ser **devolvida**, o que gera uma transferência de volta, e uma devolução não se devolve.

### Cofrinhos

Um **cofrinho** é uma parte nomeada do saldo de uma carteira, como as "caixinhas" dos bancos digitais, do tipo **reserva**, **investimento** ou **objetivo**. Um objetivo pode ter valor e data alvo, e então mostra o progresso e quanto separar por mês.

- O saldo que receitas, despesas, transferências e conciliações movimentam é o **saldo livre**; o **total** da carteira é o livre mais os cofrinhos. Nas carteiras com cofrinhos, a lista mostra as colunas Total e Livre, e o detalhe e o extrato mostram os dois.
- **Guardar** leva dinheiro do saldo livre para um cofrinho, e **resgatar** traz de volta. Cada movimentação é uma linha do extrato do saldo livre, com a origem "cofrinho", e entra no histórico do cofrinho. Ela é definitiva, como a transferência: desfaz-se com outra no sentido contrário.
- Um cofrinho nunca fica negativo e só se exclui com saldo zero. A soma dos cofrinhos do tipo reserva é a **reserva atual** da Visão geral.

### Importações

**Importações** traz o OFX do banco para dentro do sistema, num de dois destinos: a **fatura** de um cartão (OFX de cartão de crédito) ou uma **carteira** (OFX de conta). Escolhem-se o destino, um período aberto e o arquivo; tudo o que a importação cria entra nesse período.

- O arquivo é lido em segundo plano, e a importação vira um **rascunho** para conferir. Cada linha tem uma ação sugerida, que se troca: **Criar**, **Vincular** a um lançamento em aberto (como o que um recorrente lançou), **Lançar recorrente** ou **Criar recorrente** (cartão), **Pagamento de fatura**, **Transferência** ou **Cofrinho** (carteira) e **Ignorar**. As sugestões usam as parcelas, os recorrentes, o que já foi importado e o que se decidiu para o mesmo nome na última vez.
- O rascunho salva a cada mudança e aceita ações em lote. Ele só é **salvo** com todas as linhas resolvidas, e tudo entra numa transação.
- Uma importação salva pode ser **desfeita**, enquanto os períodos envolvidos estão abertos: tudo o que ela criou, pagou ou vinculou volta ao que era.
- "Importar fatura", no detalhe da fatura, e "Importar extrato", no extrato, abrem a nova importação já preenchida.

Só OFX: CSV não é lido.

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
- **Fechar a fatura** gera um **pagamento de fatura**, que é um movimento em aberto com a carteira sugerida para pagar. Pagá-lo tira o dinheiro da carteira. **Excluir o pagamento** reabre a fatura. Uma fatura sem compras não mostra a ação de fechar.
- A lista de faturas filtra por período, cartão e situação (abertas, fechadas ou pagas).

### Períodos financeiros

Um período tem nome, datas de início e fim, e metas opcionais de receita e de despesa. As datas não se sobrepõem. Ao criar um período, os recorrentes automáticos são lançados e as faturas abertas dos cartões são criadas. Um período que passou da data final continua aberto, aceita lançamentos e aparece como **expirado**. Só se edita (nome e metas) ou se exclui um período aberto.

### Fechamento e resultados

O **fechamento** mostra o que falta para encerrar um período:

- as **pendências**, isto é, os movimentos em aberto, que se **pagam** ou se **movem** para outro período aberto;
- as **faturas**, já que uma fatura aberta com compras impede o fechamento (uma fatura sem compras fecha sozinha com valor zero).

Ao **fechar o período**, o resultado é gravado: receitas pagas menos despesas pagas (os pagamentos de fatura pagos contam como despesa), e o acumulado com os períodos anteriores. O período fica congelado: movimentos, compras e faturas não mudam mais. **Reabrir** só vale para o último período encerrado, apaga o resultado e descongela o período.

## Dashboards

Seção **Dashboards** (exige a área `DASHBOARDS`), com três visões. Os filtros ficam na URL.

- **Visão geral**, por ano ou em todos os períodos: receitas, despesas e resultado em regime de caixa (o mesmo critério do resultado gravado no fechamento), com a nota do que está no cartão a pagar; taxa de poupança, períodos no vermelho, acumulado, custo de vida (a mediana da despesa dos últimos 12 períodos encerrados) e a **reserva** atual contra a ideal; o resultado por ano, o gráfico mensal e a tabela por período. No fim, o bloco **Confiabilidade** compara o acumulado com a soma dos saldos das carteiras, mostra os ajustes de conciliação e o peso das classificações genéricas. A Visão geral substitui o antigo Fluxo financeiro, cuja rota redireciona para ela.
- **Período**, por período financeiro (o padrão é o atual): meta × realizado num semáforo, o uso do orçamento de cada centro de custo (com os descendentes) e uma sugestão de orçamento pelo histórico, fixos × variáveis, os próximos 30 dias e os cartões.
- **Composição**, por ano ou em todos os períodos: para onde vai o dinheiro (as maiores despesas por centro de custo, com drill-down, e por classificação), a sazonalidade pela data de cada gasto e as fontes de renda.

Os períodos abertos aparecem como **provisórios**, e os encerrados usam o resultado gravado.

## Cadastros

Seção **Cadastros** (exige a área `REGISTRATION`). Cada cadastro tem lista paginada com busca e abas de situação, formulário de criação e edição e tela de detalhe, e a exclusão sempre pede confirmação:

- **Carteiras**, com os cofrinhos e as conciliações no detalhe
- **Cartões** (de crédito)
- **Centros de custo**, em hierarquia, com o nome completo (pai e filho) e orçamento opcional de receita e de despesa, em valor
- **Classificações**, de receita e de despesa; uma classificação pode ser marcada como **genérica** ("Outras despesas", por exemplo), o que o bloco Confiabilidade usa

Toda listagem aceita ordenar pelo nome. Por padrão ela abre pela data de criação, do mais novo para o mais velho, e algumas telas abrem em outra ordem: os centros de custo pelo nome completo, os movimentos pelo vencimento e os períodos pelo início. Uma instância nova começa sem cadastros; o [[Sample data]] traz um cadastro inicial.

## Configurações

Seção **Configurações** (exige a área `ADMINISTRATION`):

- **Usuários**: o administrador cria contas (com ou sem e-mail de ativação) e edita nome, idioma e áreas de acesso; **aprova** contas que se cadastraram sozinhas, escolhendo as áreas na hora, e **bloqueia** ou **desbloqueia** contas aprovadas; redefine a senha e **reseta o TOTP** de um usuário; e remove usuários.
- **Parâmetros**: as configurações da instância, que valem para todos os usuários. Hoje, quantos meses de custo de vida a reserva ideal cobre (6 por padrão).
- **E-mail**: o servidor SMTP, o remetente, o e-mail de teste e o envio ligado ou desligado ([[E-mail]]).
- **Integrações**: o item aparece no menu, mas ainda não leva a nenhuma tela.

As permissões são **por área**, uma role para cada: `DASHBOARDS`, `FINANCIAL`, `REGISTRATION` e `ADMINISTRATION` (na interface, Dashboards, Financeiro, Cadastros e Configurações). Os dados são compartilhados entre todos os usuários, e as roles decidem quem vê ou muda o quê. Detalhes em [[Modelo de segurança|Modelo de seguranca]].

## Conta e acesso

- **Auto-cadastro** com ativação por e-mail. Uma conta ativada continua `PENDING` até um administrador aprová-la.
- **Recuperação de senha** por e-mail.
- **Verificação em dois fatores (TOTP)** com aplicativo autenticador, obrigatória por padrão, e **dispositivos confiáveis** que dispensam o código por 30 dias.
- **Login com Google**, opcional e desligado por padrão ([[Login com Google]]).
- **Logout por inatividade** depois de 60 minutos.
- **Minha conta**, no menu do usuário, com as abas Perfil, Preferências, Notificações, Senha e Segurança: cada pessoa troca o próprio nome, o idioma e a senha (que encerra as outras sessões), liga ou desliga os avisos de vencimento e vê e revoga os dispositivos confiáveis.
- Ao abrir o sistema, a sessão é restaurada com uma tela de carregamento; se o server não responde, aparece uma tela de erro com "Tentar de novo", em vez de mandar para o login.

## E-mails

O sistema envia e-mails de ativação, recuperação de senha, aprovação, bloqueio e desbloqueio de conta, aviso de conta pendente para os administradores e avisos de segurança (senha alterada, TOTP resetado, conta Google vinculada), no idioma de cada usuário. Também envia os **avisos de vencimento**: um e-mail por dia, só quando algum movimento em aberto vence naquele dia, e toda sexta um resumo dos vencimentos da semana seguinte. Eles vão para quem tem a área `FINANCIAL` e não desligou os avisos em Minha conta. Nada sai enquanto o administrador não salva o servidor e liga o envio em Configurações → E-mail. Veja [[E-mail]].

## Idioma e aparência

A interface fala **português do Brasil** e **inglês**. O idioma é uma preferência do perfil e também vale para os e-mails. O tema é claro, escuro ou o do sistema, no estilo visual "Caderno verde", e as telas se ajustam ao celular. O dinheiro é sempre em reais.

## O que ainda não existe

- **Integrações.** O item aparece em Configurações, mas ainda não leva a nenhuma tela.
- **Importação de CSV.** As importações leem só OFX.
- **Migração de dados da v3.** Uma instância da v4 começa vazia.

**Investimentos não são portados** para a v4: eles vivem no [InvestLog](https://investlog.com.br/). Uma carteira do tipo investimento no webBudget é só uma carteira comum, e um cofrinho do tipo investimento só diz onde o dinheiro está e quanto há.
