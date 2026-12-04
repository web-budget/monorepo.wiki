# Visão geral

O webBudget organiza as finanças em **períodos financeiros** (em geral, um por mês). Movimentos, compras de cartão e faturas pertencem a um período, e fechar o período grava o resultado dele. Esta página explica os conceitos e as regras que a tela não deixa óbvias.

## Conceitos

| Conceito | O que é |
|---|---|
| **Carteira** | Onde o dinheiro está: conta, reserva, dinheiro em espécie. Cada mudança de saldo vira uma linha do extrato. |
| **Cofrinho** | Uma parte nomeada do saldo de uma carteira (reserva, investimento ou objetivo), como as "caixinhas" dos bancos digitais. |
| **Cartão** | Só de crédito. Cada período tem uma fatura aberta por cartão. |
| **Centro de custo** | Para onde vai o dinheiro (moradia, transporte...), em hierarquia, com orçamento opcional. |
| **Classificação** | O que é o lançamento (aluguel, mercado, salário...), de receita ou de despesa. Uma classificação **genérica** ("Outras despesas") é medida à parte nos dashboards. |
| **Movimento** | Uma receita ou despesa de um período, em aberto ou paga. |
| **Recorrente** | Um modelo que lança movimentos ou compras de cartão a cada período: fixo ou variável, por tempo indeterminado ou em parcelas. |

## Regras que valem saber

**Saldo livre e total.** Receitas, despesas, transferências e conciliações mexem no **saldo livre** da carteira. O **total** é o livre mais os cofrinhos. Guardar e resgatar só move dinheiro entre o livre e o cofrinho.

**Conciliar é a única forma de ajustar um saldo.** Informe o saldo que o banco mostra; se houver diferença, o sistema pede o motivo e lança um ajuste, que não entra no resultado do período.

**O que está pago não muda.** Um movimento pago não se edita nem se exclui: desfaça o pagamento antes. Transferências e movimentos de cofrinho são definitivos e se desfazem com outro no sentido contrário.

**Cartão gera despesa no fechamento da fatura.** As compras entram na fatura aberta do período. Fechar a fatura cria um *pagamento de fatura*, que é um movimento em aberto; é pagá-lo que tira o dinheiro da carteira e conta como despesa.

**Recorrentes automáticos e manuais.** Os automáticos lançam quando o período é criado; os manuais, pelo lançamento em lote. Uma compra parcelada no cartão vira um recorrente.

**Fechar o período congela os seus movimentos, compras e faturas.** O fechamento exige que não haja movimentos em aberto (pague ou mova para outro período) nem fatura aberta com compras. O resultado gravado é receita paga menos despesa paga, em regime de caixa. Só o último período fechado pode ser reaberto.

**Importação só de OFX.** O arquivo vira um rascunho em que cada linha recebe uma ação sugerida (criar, vincular a um lançamento existente, transferência, ignorar...). Nada é gravado até todas as linhas estarem resolvidas, e uma importação salva pode ser desfeita enquanto os períodos estão abertos.

**Dashboards.** Os períodos abertos aparecem como provisórios; os fechados usam o resultado gravado. A reserva ideal é calculada a partir do custo de vida e do número de meses definido em Configurações → Parâmetros.

## Usuários e permissões

Os dados são **compartilhados** por todos os usuários da instância: o sistema serve a uma pessoa ou a uma família, não a clientes separados. O acesso é por área, uma role para cada:

| Role | Seção |
|---|---|
| `DASHBOARDS` | Dashboards |
| `FINANCIAL` | Financeiro |
| `REGISTRATION` | Cadastros |
| `ADMINISTRATION` | Configurações (usuários, parâmetros, e-mail) |

Quem se cadastra sozinho só entra depois de um administrador aprovar a conta e escolher as áreas. Detalhes em [[Modelo de segurança|Modelo de seguranca]].

## O que não faz

- **Investimentos** ficam no [InvestLog](https://investlog.com.br/). Uma carteira ou um cofrinho do tipo investimento só diz onde o dinheiro está.
- **Importação de CSV** e **migração de dados da v3** não existem: uma instância nova começa vazia.
