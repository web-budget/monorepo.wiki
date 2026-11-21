# Visão geral e funcionalidades

O que o webBudget v4 faz hoje. A versão 4 está em fase `alpha` e ainda está sendo portada da v3: o que não aparece aqui ainda não existe no código.

## Cadastros

Seção **Cadastros** (exige a área `REGISTRATION`). Cada cadastro tem lista paginada com busca e abas de situação, formulário de criação e edição e tela de detalhe, e a exclusão sempre pede confirmação:

- **Carteiras**
- **Cartões**
- **Centros de custo**, em hierarquia, com o nome completo (pai e filho)
- **Classificações**
- **Períodos financeiros**

Toda listagem abre ordenada pela data de criação, do mais novo para o mais velho, e aceita ordenar pelo nome.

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

## E-mails

O sistema envia e-mails de ativação, recuperação de senha, aprovação, bloqueio e desbloqueio de conta, aviso de conta pendente para os administradores e avisos de segurança (senha alterada, TOTP resetado, conta Google vinculada), no idioma de cada usuário. Veja [[E-mail]].

## Idioma e aparência

A interface fala **português do Brasil** e **inglês**. O idioma é uma preferência do perfil e também vale para os e-mails. O tema é claro, escuro ou o do sistema, no estilo visual "Caderno verde". O dinheiro é sempre em reais.

## O que ainda não existe

- **Financeiro e dashboards no client.** As seções existem no menu, mas as telas de movimentos e os gráficos ainda não foram portados: o Financeiro mostra os itens como "Em breve" e os dashboards mostram um espaço reservado. O server já expõe os endpoints de movimentos do período e recorrentes.
- **Investimentos.** Não são portados para a v4.
