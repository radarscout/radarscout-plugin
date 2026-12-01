---
name: acoes-repricer
description: "Muda preço, preço mínimo, preço máximo, custo, margem mínima e a regra do Repricer em anúncios da Amazon e do Mercado Livre — um anúncio ou até 500 de uma vez — sempre com prévia e confirmação. Use quando o usuário pedir para mudar o preço de um SKU, travar uma lista no preço atual, definir mínimo e máximo, trocar entre PMI e mínimo manual, corrigir o custo ou a margem mínima, ligar/desligar o Repricer num anúncio ou trocar a automação (estratégia de preço)."
---

# Ações no Repricer

Aqui a conversa **muda o preço e as regras de verdade** no marketplace. Para entender o que o Repricer fez e por quê, use a skill `repricer` — esta é o passo seguinte, quando o vendedor decidiu agir.

**Conta:** exige `seller_account_id` (via `whoami` do `radarscout`) e o app **Repricer** com plano ativo (`entitlements.repricer`). Repricer não tem preview: sem plano ativo, diga isso em vez de tentar. Vale para contas **Amazon** e **Mercado Livre**.

## A regra que não se quebra

Toda ferramenta daqui roda **em simulação por padrão**: sem `execute:true` ela mostra o antes e o depois e nada muda.

1. **Leia antes.** Ache o anúncio com `list_seller_offers` / `get_seller_offer` (skill `ofertas`): preço atual, mínimo, máximo, PMI, custo. Nunca chute o valor de hoje.
2. **Simule.** Chame sem `execute` e mostre o de-para (hoje → proposto) e a faixa permitida.
3. **Peça confirmação explícita** daquele valor, naquele anúncio (ou naquela lista).
4. **Só então** repita com `execute:true`.

Toda resposta aplicada traz `undo` com a chamada que volta ao valor anterior. Guarde-a e ofereça se o vendedor se arrepender.

## Como apontar o anúncio

Todas aceitam `offer_id` (id da oferta no Radar Scout), `sku` ou `asin` (na Amazon) / código `MLB…` (no Mercado Livre). Se o SKU ou o ASIN corresponder a mais de um anúncio, a ferramenta devolve as opções: **pergunte qual é** e chame de novo com o `offer_id`.

## As ações

| Quero… | Ferramenta | Observações |
| --- | --- | --- |
| Mudar o preço de **um** anúncio | `update_price` | Mesmo caminho do botão Publicar do Repricer. Só com o Repricer ligado e com mínimo e máximo cadastrados; recusa preço abaixo do mínimo que protege a margem ou fora da faixa. |
| Mudar preço, mínimo, máximo ou modo de preço de **vários** (até 500) | `update_price_bounds` | Cada anúncio em `offers[]`, só com o que muda (`price`, `min_price`, `max_price`, `pricing_mode`). |
| Corrigir custo ou margem mínima | `update_product_cost_and_margin` | Recalcula o mínimo que protege a margem (na Amazon, o novo mínimo também vai para a Amazon). |
| Ligar/desligar o Repricer ou trocar a automação | `set_repricer_rule` | `available_automations` lista as automações da conta; `automation_id: null` tira a automação. Mínimo e máximo não mudam aqui. |

### Preço em lote (`update_price_bounds`)

- **Modo de preço:** `pmi` = mínimo calculado pelo custo e pela margem; `manual` = mínimo digitado. Com PMI, vale **o maior** entre o calculado e o informado (`effective_min_price`).
- **Travar no preço atual:** informe preço, mínimo e máximo iguais.
- **Na Amazon**, uma faixa que deixa o preço atual de fora é recusada — mande o preço junto.
- Preço novo só chega ao marketplace com o Repricer **ligado** no anúncio.
- A simulação traz o resumo: quantos **mudam**, quantos **já estavam assim**, quais seriam **recusados** (com o motivo) e quais **não foram encontrados**. Mostre esse resumo, não as 500 linhas.
- Com `execute:true` a gravação roda **em segundo plano**: o resultado aparece no Repricer, em Atualização em massa e em Atividades. Não diga que "já mudou tudo" — diga que foi enviado e onde acompanhar.

### Regra do anúncio (`set_repricer_rule`)

O Repricer só mexe no preço quando o anúncio está **ligado**, tem **automação** e tem **preço mínimo**. A resposta diz o que falta em `missing` e se ficará `armed`. Se faltar o mínimo, o caminho é `update_product_cost_and_margin` (PMI) ou `update_price_bounds` (mínimo manual).

## Mercado Livre

- `set_repricer_rule` recusa ligar quando o **próprio Mercado Livre controla o preço** do anúncio (automação de preços do ML). Explique e sugira desligar lá primeiro, se o vendedor quiser.
- `update_price` recusa preços **logo acima de R$ 79** que não cobrem o frete grátis obrigatório. Só fale disso quando a recusa vier — não antecipe para anúncio cuja faixa nem chega lá.

## Exemplo

> **Usuário:** "Trava esses 40 SKUs no preço de hoje até o fim da Black Friday."
> **Skill:** pega o preço atual de cada um em `list_seller_offers`, chama `update_price_bounds` com `price = min_price = max_price` por SKU, sem `execute`.
> **Resposta:** "Simulei: **36 mudam**, 2 já estavam travados e **2 seriam recusados** (SKU X e Y estão com o Repricer desligado, então o preço não iria para a Amazon). Posso aplicar nos 36?" → após o "pode", repete com `execute:true` e diz onde acompanhar.

## Cuidados

- **Custo vindo do ERP é recusado** em `update_product_cost_and_margin`: o vendedor troca a origem para "Valor fixo" no Repricer antes.
- Com o Repricer ligado, a automação **continua trabalhando** e pode mudar o preço de novo na próxima checagem. Se o vendedor quer o preço parado, o caminho é travar a faixa (mínimo = máximo) ou desligar o Repricer no anúncio.
- Este skill **não mexe em estoque**: quantidade é do sistema de gestão (ERP) do vendedor.
- Mostre a mensagem de recusa do marketplace **como ela veio** (com o código); a nossa explicação vai ao lado.
