---
name: lucro
description: "Detalha a composição do lucro de uma conta de seller (Amazon ou Mercado Livre) via cascata financeira (GMV → Receita Líquida → MC1 → MC2 → MC3), mostrando devoluções, impostos, CMV, tarifas do marketplace abertas por tipo e anúncios, e sinaliza a cobertura de CMV e as tarifas ainda estimadas. Use quando o usuário perguntar por que o lucro caiu, quiser entender margem ou custos, pedir o detalhamento de MC1–MC3, ou questionar de onde vem (ou some) o lucro."
---

# Análise de lucro (cascata financeira)

Explica **onde o lucro é formado e consumido**, etapa a etapa, em vez de só mostrar um número final. Usa a cascata de margem de contribuição do Radar.

## Conta e período

- **Conta:** exige `seller_account_id` (via `whoami` do `radarscout`; ver skill `inicio` se houver várias contas). Vale para contas **Amazon** e **Mercado Livre**, com o app **Analytics**.
- **Período:** ISO `YYYY-MM-DD`, America/Sao_Paulo, **fim exclusivo**. Sem período informado, use os **últimos 30 dias** e diga a janela.

## Passo a passo

1. Resolva conta + janela.
2. Chame a tool de cascata financeira (`get_profit_waterfall`) do `radarscout`. Ela retorna a sequência:
   - **GMV** − devoluções − impostos = **Receita Líquida**
   - Receita Líquida − **CMV** = **MC1**
   - MC1 − **tarifas do marketplace** = **MC2** — abertas por tipo em `fee_breakdown` (comissão, logística FBA, frete para o cliente final, armazenagem, mensalidade e outras)
   - MC2 − **anúncios** = **MC3** (lucro líquido)
   - mais a **cobertura de CMV** (completa / parcial / ausente) e a lista de SKUs **sem custo cadastrado**.
3. **Tarifa ainda estimada:** pedidos que o marketplace ainda não cobrou entram com tarifa **estimada**, aberta nas mesmas linhas em `fees_estimated_breakdown` (`fee_breakdown` é a parte já cobrada). Nesse caso o período sai como provisório (`fees_provisional`), com `fee_coverage_pct` = quanto da receita já foi cobrado. Avise: o MC2/MC3 de período recente **ainda pode mudar**.
4. **Reembolso de estoque** (FBA perdido/danificado e equivalente no Mercado Livre) **não é tarifa** e não entra no MC2/MC3: vem em linha própria (`reimbursements`). Mostre à parte, sem somar ao lucro.
5. Se a cobertura de CMV for parcial/ausente, **avise**: o MC1–MC3 está subestimado em lucro (custo faltando) e liste os SKUs a cadastrar.
6. Para um produto específico, complemente com a tool de detalhe de catálogo (`get_product_details`, por ASIN) quando o usuário quiser estimativas/tarifas daquele item.
7. Se o usuário não entender um termo (MC1, CMV, Receita Líquida…), use a tool de conceitos (`explain_concept`) ou a skill `glossario`.

## O que entregar

- A cascata em reais, do GMV ao MC3, mostrando quanto cada etapa **consome**.
- A maior alavanca: qual dedução mais comeu o lucro (CMV? tarifas? anúncios? devoluções?).
- **Ressalva de cobertura de CMV** sempre que não for completa.
- Resposta direta ao "por que caiu": compare com período anterior se fizer sentido.

## Exemplo

> **Usuário:** "Por que meu lucro caiu mês passado?"
> **Skill:** chama a cascata do mês e do anterior.
> **Resposta:** "Seu GMV subiu 8%, mas o **MC3 caiu 14%**. O vilão foram os **anúncios** (de R$ 3.1k → R$ 6.4k). CMV e tarifas ficaram estáveis. ⚠️ Cobertura de CMV **parcial**: 7 SKUs sem custo — o lucro real pode estar pior."

## Cuidados

- Não confunda **Receita Líquida** (pós-devoluções/impostos) com GMV.
- MC3 é o lucro final; não some anúncios/tarifas por fora.
- Sem CMV cadastrado, o MC1+ fica otimista — sempre sinalize. Para corrigir o custo de um SKU, skill `acoes-repricer` (`update_product_cost_and_margin`).
- Frete para o cliente final é tarifa (linha própria); frete de envio ao centro de distribuição (inbound) não é frete ao cliente — não misture.
- **Sem vendas no período** (`net_sales` 0, `mc3` null): informe que não há dados de lucro a detalhar; não invente cascata.
- **MC3 negativo:** lidere com o alerta de **prejuízo agregado** e aponte qual etapa (CMV, tarifas, anúncios, devoluções) virou o resultado.
