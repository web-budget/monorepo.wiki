# Demonstração

A demonstração pública roda a última versão lançada em **https://demo.webbudget.com.br**, com dados de exemplo, para experimentar o webBudget sem instalar nada.

> **Tudo o que você cria na demonstração é visto pelos outros visitantes** até o próximo reset. Não digite dados reais.

## Entrar

- **Como administrador:** a tela de login já vem com o e-mail `admin@webbudget.com.br` e a senha preenchidos. É a mesma conta para todos os visitantes.
- **Com o Google:** cria uma conta sua, que segue o fluxo normal do app ([[Login com Google]]).

O segundo fator (TOTP) não é exigido na demonstração, e o menu lateral mostra a versão seguida de `· demo`.

## O que fica travado

A demonstração liga o modo demonstração do server (`DEMO_MODE_ENABLED`, pelo perfil `railway`: veja [[Perfis do Spring]]). O server recusa estas ações, e o client deixa os controles desabilitados:

| Área | Na demonstração |
|---|---|
| Configurações → E-mail | Só leitura, sem envio de teste. Nenhum e-mail sai: avisos de vencimento, ativação, recuperação de senha e aprovação ficam só no log. |
| Configurações → Configurações | Só leitura. |
| Usuários | A conta `admin@webbudget.com.br` não pode ser editada, bloqueada, excluída, ter o papel trocado, a senha redefinida nem o TOTP redefinido. Os outros usuários seguem o fluxo normal. |
| Minha conta, na conta do administrador | Troca de senha, ativação do TOTP e vínculo com o Google recusados. Nome, idioma e avisos de vencimento ficam livres. |
| Recuperação de senha da conta do administrador | Recusada. |
| Todo o resto | Livre: cadastros, financeiro, importações (inclusive o upload de OFX) e os painéis. |

## Os dados e o reset

A cada 48 horas, às 03:00 de São Paulo, a base volta ao estado inicial: tudo o que os visitantes criaram é apagado, a conta do administrador volta ao que era, e os dados de exemplo são carregados de novo.

Os dados de exemplo são gerados a partir do mês corrente no momento do reset, então nunca ficam velhos: há seis períodos mensais anteriores já fechados, o período atual e o seguinte, abertos, com carteiras, cartões e faturas, recorrências, parcelamentos, transferências, cofrinhos, conciliações e importações. Todo valor é inventado. O gerador e o reset estão em [[Sample data]].

## Atualização

Uma release normal redeploya a demonstração com as imagens novas; os pré-lançamentos não a tocam ([[Lançamentos|Lancamentos]] e [[Pipeline de CI]]).
