---
name: ofertas
description: "Consulta as ofertas (anúncios) da conta do seller na Amazon e no Mercado Livre — SKUs com preço, estoque, logística, Buy Box e reposição (velocidade de venda, dias de cobertura, risco de ruptura) —, a saúde do estoque, o plano de reposição (quanto das vendas o estoque já cobre e o que repor para atingir uma meta, inclusive a de cobertura do Experimente o FBA da Amazon) e o histórico diário de estoque e ranking. Use quando o usuário perguntar dos SEUS anúncios/SKUs, quanto tem de estoque, quantos dias de estoque restam, o que precisa repor ou comprar, o que enviar ao FBA, como está a cobertura do Experimente o FBA, quais SKUs estão perdendo a Buy Box, se um produto ficou sem estoque e desde quando, se a venda caiu por falta de estoque ou por perda de posição, ou pedir o detalhe de um SKU específico."
---

# Ofertas do seller

Trata dos **anúncios do próprio vendedor** (os SKUs da conta conectada): preço, estoque, logística, Buy Box e reposição. Vale para contas **Amazon** e **Mercado Livre** (Buy Box e FBA são só Amazon).

**Conta:** exige o app **Analytics** (`entitlements.analytics`; em preview responde com o histórico já na plataforma). O Radar Scout **só lê** estoque — quantidade é do ERP ou do Seller Central.

**Não confunda com catálogo.** Buscar produto por ASIN/marca/preço é a skill `produtos` (oportunidades do catálogo Amazon). Aqui é o que o vendedor **já vende**.

## Conta e período

- **Conta:** exige `seller_account_id` (via `whoami` do `radarscout`).
- **Período:** ISO `YYYY-MM-DD`, **fim exclusivo**, opcional. Ele define a janela de **unidades vendidas e velocidade** usadas na leitura de reposição — não filtra quais ofertas aparecem. Sem período, a tool usa os **últimos 30 dias**; diga a janela ao apresentar velocidade ou cobertura.

## Passo a passo

1. **Listar:** `list_seller_offers` do `radarscout`. Filtros: `search` (ASIN, SKU ou título), `fulfillment` (`fba`/`fbm`/`dba`), `buybox` (`winning`/`losing`), `active_only` (padrão: só ofertas ativas). Pagina por cursor (`next_cursor`).
2. **Detalhar:** `get_seller_offer` por `listing_id` **ou** `sku` — acrescenta limites de preço/PMI, custo (CMV) e a reposição do item.
3. Se o usuário quiser saber **por que o preço mudou** naquele SKU, passe para a skill `repricer`; para **mudar** preço, mínimo ou máximo, `acoes-repricer`; se quiser **lucro**, a skill `lucro`; se o problema é o **anúncio** (inativo, suprimido, página), a skill `anuncios`.

### Visão do estoque inteiro
4. **Saúde do estoque:** `get_inventory_health` — quantos produtos zerados, críticos, em atenção e parados, com os totais de unidades disponíveis e a caminho. É a foto de hoje.
5. **Plano de reposição:** `build_replenishment_plan` — do mais urgente ao menos, com a reposição sugerida já descontando o que está a caminho do centro de distribuição, o total de unidades e quanto das vendas o estoque já cobre. Ver *Plano de reposição* abaixo.

### O que aconteceu dia a dia
6. **Histórico de estoque e ranking:** `list_stock_history` — por SKU e por dia: unidades disponíveis, se o anúncio estava ativo, logística e, na Amazon com FBA, a caminho / reservado / indisponível; mais a posição do produto em cada categoria. Padrão: 30 dias, 10 SKUs por página (`sku` filtra um só). Serve para separar **falta de estoque** de **queda de procura**: se havia estoque nos dias em que a venda parou e como o ranking andou.
   - `stock: null` = sem registro naquele dia (estoque parado há mais de 3 dias não é repetido); `ranks: null` = sem ranking. **Nunca leia `null` como zero.**
   - O histórico começa em `data_since` — antes disso não há dado. Diga isso em vez de concluir que "sempre teve estoque".

## Como ler a reposição

Cada oferta vem com `velocity_per_day` (média de unidades/dia na janela), `days_of_cover` (quantos dias o estoque atual dura nesse ritmo) e `replenishment_status`:

| Status | O que significa |
| --- | --- |
| `critical` | O estoque acaba **antes** de o fornecedor conseguir repor — risco real de ruptura. |
| `attention` | Ainda dá tempo, mas está abaixo do estoque-alvo. |
| `ok` | Cobertura confortável. |
| `no_movement` | Tem estoque e **não vendeu** na janela — parado, não é urgência de compra. |
| `out_of_stock` | Zerado e com venda no período — está perdendo venda agora. |

`no_movement` e `out_of_stock` são situações opostas: a primeira é capital parado, a segunda é venda perdida. Nunca trate as duas como "problema de estoque" genérico.

## Plano de reposição

`build_replenishment_plan` devolve, por SKU: venda por dia e por semana, dias de cobertura (`days_of_cover`, só com o estoque disponível), reposição sugerida (`reorder_qty`), curva ABC, participação nas vendas (`sales_share_pct`) e o acumulado na ordem pedida (`cumulative_share_pct`). Na resposta inteira (igual em todas as páginas): `total_units` e `covered_share_pct`.

**Critérios** (todos opcionais; sem eles, vale a configuração da conta no Analytics):
- `coverage_days` (dias de estoque desejados), `lead_time_days` (prazo até o produto estar à venda), `sales_window_days` (base de giro, 7 a 90 dias, sempre até hoje);
- filtros `fulfillment`, `abc_class`, `status`;
- `only_to_buy` (padrão `true`: só o que tem reposição) e `count_inbound` (padrão `true`: abate o que está em trânsito);
- `sort_by` (`urgency`, `abc`, `sales_share`, `reorder_qty`, `days_of_cover`), `limit` e `cursor`.

**Vendas cobertas.** `covered_share_pct` é a porcentagem das vendas (em unidades) dos itens cujo estoque disponível dura pelo menos a cobertura de cada um. Não muda com `only_to_buy` nem `count_inbound`.

**Meta de vendas cobertas.** Com `target_covered_share_pct` (1 a 100), a resposta traz `target` e marca `for_target` nos itens que a meta pede:
- `target`: `start_share_pct` (antes de repor; conta o que está em trânsito quando `count_inbound`), `reached_share_pct`, `met`, `skus` e `units`;
- a quantidade de cada item da meta é `target_qty`: o que faz o estoque durar `coverage_days`, **sem** o prazo de reposição. `reorder_qty` continua sendo a reposição completa;
- `target_strategy`: `fewest_units` (padrão — começa pelos itens mais perto da cobertura e usa menos unidades) ou `fewest_skus` (começa pelos que mais vendem: menos itens para separar e enviar, mais unidades). Diga qual usou e ofereça o outro;
- `only_for_target: true` lista só os itens da meta.

**Formato da resposta:** a cobertura primeiro, depois a tabela. Se o vendedor pedir planilha: SKU, produto, curva, venda/semana, disponível, em trânsito, cobertura (dias), repor, % vendas e % acumulado.

**Vocabulário:** fale em **repor**, **reposição sugerida**, **em trânsito** e **cobertura** — não em "comprar" nem "a caminho".

## Experimente o FBA (Amazon)

Regras da Campanha 4.0 ([termos](https://venda.amazon.com.br/termos/experimente-fba)). A partir de 01/02/2027, a tarifa de logística FBA dos produtos a partir de R$ 79 cai para 50% da tabela; abaixo de R$ 79 nada muda. A conta precisa cumprir dois critérios na validação de **todo dia 20**, que vale para o mês seguinte.

**Fonte oficial:** o painel do programa no Seller Central. Os números do Radar Scout servem para agir antes do dia 20, não garantem o benefício.

### 1. Cobertura de estoque

- **Meta padrão: 50%** das vendas cobertas por 5 semanas de estoque **no FBA** no dia 20. Passando de 50%, a conta cumpre.
- **Primeiro ciclo** (validação em 20/01/2027, vendas de 05/01 a 19/01): quem tinha menos de 30% no período de referência (05 a 19/12/2026) cumpre subindo **20 pontos** (ex.: 13% → meta 33%). O painel mostra "Sua meta de cobertura" — pergunte esse número ao vendedor. Depois do primeiro ciclo vale a meta padrão de 50% (os termos não dizem com todas as letras se a meta de evolução se repete; na dúvida, o painel manda).
- **Como a Amazon conta** (conferido em painéis reais, dez/2026): venda semanal = média das semanas do período (até 4, fechando no sábado); meta do SKU = venda semanal × 5, arredondada para cima; estoque = **disponível + reservado** no FBA na foto do dia 20; coberto = estoque ≥ meta do SKU; cobertura = soma da participação nas vendas dos SKUs cobertos. **O que está em trânsito não conta.** Produto sem venda nas 4 semanas anteriores não entra. Em datas de alta demanda a Amazon pode pedir mais semanas, com aviso de 15 dias.
- O Radar Scout conta **só o disponível** (o reservado raramente volta a ser vendável), então o número dele tende a ficar alguns pontos abaixo do da Amazon.

**Como calcular com o Radar Scout:**
1. **A meta vale no dia 20, não hoje.** Até lá o estoque continua vendendo. Dias de cobertura de hoje = **35 + dias que faltam até o próximo dia 20** (no dia 5: 35 + 15 = 50).
2. `build_replenishment_plan` com `fulfillment=["FBA"]`, `coverage_days` = esses dias, `lead_time_days=0`, `sales_window_days=28` (no primeiro ciclo, `14`), `count_inbound=false`, `only_to_buy=false`, `sort_by="sales_share"`.
3. Mostre `covered_share_pct` primeiro, ao lado da meta da conta.
4. Abaixo da meta: chame de novo com `target_covered_share_pct` = meta da conta + 5 pontos de folga (a venda pode subir até o dia 20) e `only_for_target=true`. Entregue os itens da meta com `target_qty`, o total `target.units` e `target.reached_share_pct`.
5. O estoque precisa estar **recebido no FBA até o dia 19** — lembre o prazo de recebimento da Amazon. Rotina sugerida: montar o envio entre os dias 1 e 5, conferir perto do dia 12 e ver o resultado oficial nos dias 19 e 20.

### 2. Anúncios

Investimento em anúncios de pelo menos **5% do faturamento total dos últimos 30 dias** (o TACoS; dia 19 é o último). Contas com FBA ativado antes de 05/12/2026 também cumprem subindo 1 ponto percentual sobre o período de 05 a 19/12/2026. Se a conta tem imposto configurado, o faturamento do Radar Scout sai sem imposto: perto de 5%, o número da Amazon pode ser um pouco menor.

### Preço

- Quem tem preço mínimo **manual** no Repricer não acompanha a mudança de tarifa: sugira revisar esses anúncios. Quem usa o mínimo por custo acompanha sozinho, porque a tarifa vem da Amazon.
- Para precificar hoje a reposição que vai vender em fevereiro, use `calculate_fees` com `program: "experimente-fba-4"` (skill `calculadora`).

## O que entregar

- Em lista: as ofertas que **exigem ação** primeiro (ruptura, crítico, Buy Box perdida), não a lista inteira em ordem de banco.
- Em detalhe: preço x limites, estoque x velocidade, Buy Box, com uma leitura em uma frase ("13 dias de cobertura e o fornecedor leva 20 — precisa iniciar a reposição agora").
- **Sempre a janela usada** quando falar de velocidade ou cobertura.

## Exemplo

> **Usuário:** "O que eu preciso repor?"
> **Skill:** chama `list_seller_offers` na conta.
> **Resposta:** "De 84 ofertas ativas, 6 pedem atenção. **Críticas (3):** *Fone X* (SKU FN-01) tem 9 dias de cobertura vendendo 4,2 un/dia; … **Zeradas com venda (1):** *Cabo Y* está sem estoque e vendia 2,8 un/dia — é venda perdida agora. Números da janela de 30 dias."

## Cuidados

- **Oferta ≠ produto do catálogo.** `list_seller_offers` é o que o vendedor vende; `search_products` é o catálogo Amazon. Não misture as duas na mesma tabela.
- **Sem ofertas retornadas** não quer dizer sem anúncios: os dados vêm do sync do Analytics/Repricer. Verifique se a conta está conectada e sincronizada antes de dizer que não há nada.
- `active_only` vem ligado por padrão — se o usuário procura um SKU antigo/inativo e não acha, desligue antes de dizer que não existe.
- **Cobertura depende da janela.** Uma janela curta em produto sazonal distorce a velocidade; diga a janela em vez de dar o número solto.
- Não varra todas as páginas de cursor sem o usuário pedir.
- "O que preciso repor?" com a conta inteira: prefira `build_replenishment_plan` (já ordenado e somado) a montar a lista a partir das ofertas.
