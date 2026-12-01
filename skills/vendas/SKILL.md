---
name: vendas
description: "Resume o desempenho de vendas de uma conta de seller (Amazon ou Mercado Livre) num período — GMV (faturamento bruto), itens de pedido, ticket médio, devoluções e lucro líquido MC3 — e destaca os produtos campeões. Use quando o usuário perguntar como foram as vendas, pedir um panorama de faturamento ou desempenho, falar em GMV/ticket médio/taxa de devolução, ou quiser comparar períodos. Também lista pedidos pedido a pedido, com a tarifa de cada um — para conferir contra o ERP, achar um pedido específico ou ver cancelados — e mostra sessões, conversão e Buy Box por produto (Amazon)."
---

# Revisão de vendas

Entrega um panorama interpretado das vendas de um período: indicadores de topo + produtos que mais venderam. Não despeja linhas cruas — resume e contextualiza em pt-BR.

## Conta e período (pré-requisitos)

- **Conta:** vale para contas **Amazon** e **Mercado Livre**, com o app **Analytics** (`entitlements.analytics`). Toda consulta exige `seller_account_id`. Se ainda não foi resolvido nesta conversa, obtenha via tool de identidade (`whoami`) do servidor `radarscout`; se houver mais de uma conta, pergunte qual (ver skill `inicio`). Reaproveite o id nas chamadas seguintes.
- **Período:** datas ISO `YYYY-MM-DD`, fuso America/Sao_Paulo, **fim exclusivo** (`period_end` não conta). Se o usuário não der período, use os **últimos 30 dias** e diga qual janela usou. "Este mês" = dia 1 até amanhã (exclusivo). "Semana passada" = segunda a domingo da semana anterior.

## Passo a passo

1. Resolva `seller_account_id` (ver acima) e a janela de datas.
2. Chame a tool de panorama de vendas (`get_sales_overview`) do `radarscout` com `seller_account_id`, `period_start`, `period_end`. Ela traz GMV, número de itens de pedido, ticket médio, **unidades devolvidas e taxa de devolução** (`refund_rate_pct` = devolvidas ÷ pedidas) e **lucro líquido MC3** (já após CMV, tarifas do marketplace e anúncios) — o mesmo MC3 da cascata de `get_profit_waterfall`.
3. Chame a tool de ranking de produtos (`list_top_products`) com a mesma janela. Padrão: `sort=profit` (lucro líquido). Use `sort=margin` se o usuário falar em margem. Ela sinaliza SKUs com **margem negativa** (prejuízo).
4. Para comparar períodos, repita os passos 2–3 na janela anterior e mostre as variações (R$ e %).
5. **Por que vendeu menos?** (Amazon) `get_sales_traffic_by_item` — sessões, visualizações, unidades, faturamento, conversão e Buy Box por ASIN. Separa "menos gente chegou" (sessões caíram) de "chegou e não comprou" (conversão caiu) de "perdi a Buy Box". O histórico por item começa em `data_since`. Se a suspeita for falta de estoque, `list_stock_history` (skill `ofertas`).

## Pedido a pedido

Quando o vendedor quer **conferir pedidos** (bater com o ERP, achar um pedido, ver cancelados), use `list_orders` com a mesma conta e janela (Amazon e Mercado Livre):

- **Grão:** padrão é um registro por pedido (SKUs em `items[]`); `granularity: "item"` dá uma linha por SKU, como a tela Pedidos do Analytics.
- **Filtros:** `status_group` (`all` — padrão, **inclui cancelados** —, `shipped`, `in_transit`, `pending`, `cancelled`, `problem`) e `search` (número do pedido, SKU, ASIN ou nome do produto).
- **Valor decomposto:** `items_total` é a soma dos preços unitários da Amazon e **não inclui frete**; frete, desconto promocional e imposto vêm em campos separados. Divergência com o ERP quase sempre está num desses campos — aponte qual.
- **Tarifa por pedido:** cada pedido e cada item trazem a tarifa do marketplace (`fees`, negativa) e a origem (`fee_origin`): `estimated` enquanto o marketplace não lançou a tarifa, `charged` quando já lançou, `cancelled` quando o pedido foi cancelado sem cobrança (tarifa 0), `null` quando o marketplace não informa. Pedido recente com tarifa estimada ainda pode mudar — diga isso.
- **Não compare contagens entre tools:** `total_orders` conta **pedidos** distintos (com cancelados, se não filtrar); o `orders` de `get_sales_overview` conta **itens de pedido** do relatório Sales & Traffic, sem cancelados. Os dois não batem, e não devem.
- Pagina por `cursor` (padrão 50, máximo 200). Não varra tudo sem o vendedor pedir.
- Não há CPF nem endereço do comprador na resposta — não prometa esse dado.

## O que entregar

- Abertura com os números-chave do período (GMV, pedidos, ticket médio, MC3), em reais.
- 3–5 produtos campeões por lucro (ou margem, se pedido).
- **Alerta** se algum top produto estiver com margem negativa.
- Em comparação de períodos: variação de cada indicador e uma frase de leitura ("vendeu mais mas lucrou menos porque…").

## Exemplo

> **Usuário:** "Como foram as vendas esse mês?"
> **Skill:** resolve a conta, define a janela (01→amanhã), chama panorama + ranking.
> **Resposta:** "Em junho (até hoje): **GMV R$ 84.200**, 612 itens, ticket médio R$ 137, **lucro MC3 R$ 11.900**. Campeões por lucro: 1) Fone X (R$ 2.100)… ⚠️ O SKU *Cabo Y* está no top de vendas mas com **margem negativa**."

## Cuidados

- MC3 já é líquido — não some tarifas/anúncios "de novo" por cima.
- **Sem vendas** (GMV 0 / lista vazia): diga claramente que não há vendas nessa conta e período; ofereça outra conta (o usuário pode ter várias) ou outra janela. A ingestão pode atrasar dados muito recentes.
- **MC3 agregado negativo:** abra com o alerta de **prejuízo** — vendeu, mas o lucro líquido ficou negativo —, não só com o GMV. Encaminhe à skill `lucro` para achar a etapa que virou o resultado.
- `list_top_products` pagina por cursor; para um panorama, a primeira página (até 50) basta. Não varra todas as páginas sem o usuário pedir.
- Se o lucro vier estranho, pode faltar CMV cadastrado — encaminhe para a skill `lucro` (que reporta a cobertura de CMV).
