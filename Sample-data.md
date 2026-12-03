# Sample data

Uma instância nova do webBudget começa sem centros de custo nem classificações. O `sample-data/` do monorepo traz um cadastro inicial pronto: um SQL que se carrega uma vez, à mão, e que continua editável no app como qualquer outro cadastro.

## Quando rodar

Depois da primeira subida do server, e **antes do primeiro lançamento**: o cadastro serve de base para os movimentos, e carregá-lo depois de você ter criado centros de custo e classificações próprios pode esbarrar nos mesmos nomes.

## Pré-requisitos

- O PostgreSQL do `server/compose.yaml` no ar (o container `webbudget-postgres`). Quem sobe o server com `./gradlew bootRun` já o tem; veja [[Desenvolvimento local]].
- O server com as migrações do Liquibase concluídas e o usuário `admin@webbudget.com.br` criado, o que acontece na primeira subida. O script confere isso antes de carregar e não grava nada se o admin não existir.
- Docker: o script roda `docker exec -i <container> psql`, então não precisa do `psql` na máquina.

## Como rodar

Na raiz do monorepo:

```bash
./sample-data/load-sample-data.sh
```

No Windows, pelo PowerShell:

```powershell
./sample-data/load-sample-data.ps1
```

Os padrões são os do `server/compose.yaml`. Sobrescreva o que precisar, em qualquer ordem:

| Parâmetro | Padrão |
|---|---|
| `--container` | `webbudget-postgres` |
| `--db` | `webbudget` |
| `--user` | `sa_webbudget` |

```bash
./sample-data/load-sample-data.sh --container outro-container --db outro_banco
```

## Não é idempotente

Rode **uma vez**. Uma segunda execução falha no nome das classificações, que é único, e, como a carga é uma transação só, não grava nada. Para recomeçar, apague os centros de custo e as classificações pelo app (ou recrie o banco) e carregue de novo.

## O que o SQL cria

O cadastro mora em `sample-data/registrations.sql`, incluído pelo `sample-data.sql` (o `load-sample-data.sh` e o `.ps1` copiam os dois para o container, então o comando de carga é o mesmo). Só cadastros, todos ativos e sem descrição: nenhum período, carteira, cartão ou movimento. Os centros de custo ficam sem orçamento.

**Centros de custo (14)**, pela regra 50/30/20:

| Grupo | Centros de custo |
|---|---|
| Essenciais | Moradia, Alimentação, Transporte, Saúde, Educação |
| Estilo de vida | Lazer, Pessoal |
| Futuro | Reserva, Investimento, Dívidas |
| Renda | |

Os grupos são centros de custo pai, e o nome completo dos filhos segue o formato `Pai > Filho`, como no app (por exemplo, `Essenciais > Moradia`).

**Classificações (41)**, em lista plana:

- **Despesa (33):** Aluguel ou prestação, Condomínio, Energia, Água, Gás, Internet e telefone, Manutenção da casa, Móveis e eletrodomésticos, Mercado, Refeições fora, Delivery, Combustível ou recarga, Transporte público e apps, Manutenção do veículo, Estacionamento e pedágio, Seguro do veículo, Plano de saúde, Consultas e exames, Farmácia, Academia e esportes, Mensalidade escolar, Cursos e livros, Passeios e eventos, Viagens, Streaming e assinaturas, Vestuário, Cuidados pessoais, Presentes e doações, Pets, Impostos e taxas, Tarifas bancárias e juros, Parcela de dívida e Outras despesas.
- **Receita (8):** Salário, 13º e férias, Renda extra e serviços, Rendimentos, Reembolsos, Restituições, Venda de bens e Outras receitas.

"Outras despesas" e "Outras receitas" vêm marcadas como **genéricas**, a marcação que o bloco Confiabilidade da Visão geral usa para medir o peso do que não foi classificado ([[Visão geral e funcionalidades|Visao geral e funcionalidades]]).

## Dados de demonstração

Além do cadastro, o `sample-data/` traz o gerador da [[demonstração|Demonstracao]] pública: `demo-data.sql` cria, em cima do cadastro, oito períodos mensais ancorados no mês corrente na hora da carga (o atual, o seguinte e os seis anteriores). Os seis anteriores já saem fechados, como o fechamento do app os deixa, e o atual e o seguinte ficam abertos. Todo valor é inventado e a variação vem de um hash fixo, então duas cargas no mesmo dia dão exatamente o mesmo conteúdo.

O gerador cria:

- cinco carteiras (duas contas, uma reserva, uma carteira de investimentos e o dinheiro em espécie), dois cofrinhos e dois cartões com uma fatura por período;
- salário, aluguel, condomínio, energia, internet, streaming, academia e plano de saúde como recorrências, com reajuste de valor, uma recorrência esquecida e um parcelamento de reforma, mais três parcelamentos no cartão;
- dezenas de movimentos por período entre despesas e receitas avulsas, compras no cartão, transferências entre carteiras e movimentos de cofrinho, e uma conciliação com diferença em cada período fechado;
- o resultado gravado dos períodos fechados e duas importações de fatura (uma salva e um rascunho pronto) com as memórias de nome.

O extrato de cada carteira é escrito como o app escreve, então o saldo de cada carteira é o da última linha do extrato.

### Recarregar a base

O `reset-demo-data.sql` devolve a base ao estado da demonstração numa transação só: apaga todo dado de `financial` e `registration`, limpa o que um visitante cria em `administration` (usuários além do admin, dispositivos confiáveis, tentativas de ativação e de recuperação e as configurações da instância), volta a configuração de e-mail a desligada, restaura o admin (nome `Administrador`, ativo e aprovado, idioma português, avisos de vencimento ligados, sem TOTP, sem vínculo com o Google e com todos os papéis) e recarrega `registrations.sql` e `demo-data.sql`. A senha do admin não muda. Uma falha em qualquer passo desfaz tudo, sem deixar a base apagada.

Localmente, a partir da raiz do monorepo, contra o Postgres do `server/compose.yaml`:

```bash
psql "postgresql://sa_webbudget:sa_webbudget@localhost:5433/webbudget" -v ON_ERROR_STOP=1 -f sample-data/reset-demo-data.sql
```

**Atenção:** o reset apaga **tudo** o que há em `financial` e `registration` e todo usuário que não seja `admin@webbudget.com.br`. Não rode contra uma base com dados que você quer manter.

Na demonstração do Railway, o mesmo script roda sozinho a cada 48 horas (03:00 em São Paulo) por um serviço de cron do repositório [web-budget/railway-demo](https://github.com/web-budget/railway-demo). A cada execução, ele baixa os três scripts de `sample-data/` da release mais recente do monorepo, então o reset sempre corresponde à versão que a demonstração roda, e executa o `psql` com a variável `DATABASE_URL`. O serviço e o cron são configurados à mão no Railway, como descrito no README daquele repositório.
