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

Só cadastros, todos ativos e sem descrição: nenhum período, carteira, cartão ou movimento. Os centros de custo ficam sem orçamento.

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
