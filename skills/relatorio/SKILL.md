---
name: relatorio
description: "Gera um briefing diário ou semanal do negócio em formato narrativo — vendas, lucro, produtos campeões, saúde do repricer, próximo repasse e anúncios — numa visão única. Use quando o usuário pedir um relatório semanal ou diário, um resumo geral, um 'como está meu negócio', ou um panorama consolidado da operação."
---

# Relatório (briefing do negócio)

Consolida as várias frentes do Radar num **texto corrido**, não em planilhas soltas. É a visão "abre o dia/semana e me diz o que importa".

## Conta e período

- **Conta:** exige `seller_account_id` (via `whoami` do `radarscout`).
- **Período:** "diário" = ontem→hoje (exclusivo); "semanal" = últimos 7 dias. ISO `YYYY-MM-DD`, America/Sao_Paulo, fim exclusivo. Sempre diga a janela usada.

## Passo a passo

Reúna as peças (reaproveitando o mesmo `seller_account_id` e janela), na ordem:

1. **Vendas:** tool de panorama (`get_sales_overview`) — GMV, pedidos, ticket, MC3.
2. **Campeões:** tool de ranking (`list_top_products`, `sort=profit`) — top 3–5 + alerta de margem negativa.
3. **Lucro:** tool de cascata (`get_profit_waterfall`) — MC3 e a maior deducão; ressalva de cobertura de CMV se parcial/ausente.
4. **Repricer:** tool de resumo (`get_repricer_summary`) — Buy Box win rate + aumentos/reduções; sinalize erros ou tudo em safe mode.
5. **Repasse:** tool de resumo de repasses (`get_settlement_summary`) — próximo depósito (quando/quanto).
6. **Estoque** (com `analytics`): `get_inventory_health` — zerados e críticos. Uma linha basta; detalhe só se houver ruptura.
7. **Saúde da conta** (Amazon): `get_account_health` — só entra no texto se houver alerta (defeito de pedido, cancelamento acima da meta, violação).
8. **Anúncios** (só se `performance` estiver liberado no `whoami`): `get_ads_overview` — investimento, vendas de anúncios e ACoS/ROAS, com a ressalva dos ~3 dias recentes imaturos. Se algo mudou no período, `list_ads_daily_performance` mostra em que dia.

Se alguma tool falhar ou vier vazia, siga com as demais e diga o que faltou — não trave o relatório inteiro.

## O que entregar

Um briefing narrativo curto, em pt-BR, com esta espinha:
- **Manchete** do período (vendeu/lucrou mais ou menos, em uma frase).
- **Vendas & lucro** com os números-chave.
- **Destaques** (campeões) e **alertas** (margem negativa, CMV faltando, repricer com erro/safe mode, produto zerado vendendo, alerta da Amazon na saúde da conta).
- **Dinheiro a caminho** (próximo repasse).
- Fecho com 1–2 ações sugeridas, quando houver sinal claro.

## Exemplo

> **Usuário:** "Me dá o relatório da semana."
> **Resposta (resumo):** "**Semana boa: GMV R$ 51k (+9%), MC3 R$ 7.8k (+4%).** Campeão: Fone X (R$ 1.9k de lucro). ⚠️ Cabo Y vendendo no prejuízo. Repricer saudável (Buy Box 72%, mais reduções que aumentos). 💰 Próximo repasse ~R$ 12k em 19/06. Sugestão: revisar o preço mínimo do Cabo Y."

## Cuidados

- É um resumo: não cole tabelões. Sintetize.
- Respeite as ressalvas das tools (CMV parcial, ingestão de repasse incompleta, safe mode).
- Pode ser disparado manualmente como `/relatorio` ou automaticamente quando o usuário pede um resumo geral.
