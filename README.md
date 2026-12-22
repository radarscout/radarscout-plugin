<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.png">
  <img alt="Radar Scout — sua operação na Amazon, pela conversa. Vendas, lucro, estoque, preço e Amazon Ads no Claude, no ChatGPT e no seu agente de código." src="./assets/hero-light.png">
</picture>

<p align="center">
  <a href="#comece-em-1-minuto"><img alt="Claude" src="https://img.shields.io/badge/Claude-pronto-9A47EA?style=flat-square&logo=claude&logoColor=white"></a>
  <a href="https://chatgpt.com/plugins/plugin_asdk_app_6abd2a9df4c08191b1aabbc66c943dae"><img alt="ChatGPT" src="https://img.shields.io/badge/ChatGPT-pronto-9A47EA?style=flat-square&logo=openai&logoColor=white"></a>
  <a href="#comece-em-1-minuto"><img alt="Cursor, Windsurf, VS Code, Codex" src="https://img.shields.io/badge/Cursor%20·%20Windsurf%20·%20VS%20Code%20·%20Codex-pronto-0F172A?style=flat-square"></a>
  <img alt="58 comandos" src="https://img.shields.io/badge/comandos-58-0F172A?style=flat-square">
  <img alt="15 skills" src="https://img.shields.io/badge/skills-15-0F172A?style=flat-square">
  <a href="./LICENSE"><img alt="Licença MIT" src="https://img.shields.io/badge/licença-MIT-475569?style=flat-square"></a>
</p>

<p align="center">
  <b><a href="#comece-em-1-minuto">Comece em 1 minuto</a></b> ·
  <a href="#o-que-você-pode-pedir">O que você pode pedir</a> ·
  <a href="#você-confirma-ele-executa">Segurança</a> ·
  <a href="#as-15-skills">Skills</a> ·
  <a href="#os-58-comandos">Comandos</a> ·
  <a href="https://docs.radarscout.com.br/docs/ai-assistant?utm_source=github&utm_medium=referral&utm_campaign=radarscout_plugin&utm_content=nav_docs">Documentação</a>
</p>

---

Conecte sua conta da **Amazon** ou do **Mercado Livre** ao Radar Scout e converse com a sua operação em português: o agente lê os **seus números** — vendas, lucro real até o MC3, estoque, repasses, preço e anúncios — e, quando você manda, **executa**: ajusta lance, negativa termo, muda preço, corrige custo, cria campanha, cadastra produto. Sempre mostrando antes o que vai mudar.

Funciona no **Claude**, no **ChatGPT** e em qualquer agente de código (Claude Code, Cursor, Windsurf, VS Code Copilot, Codex, Gemini).

## O que você pode pedir

<table>
<tr>
<td width="56" valign="top"><img src="./assets/app-analytics.svg" width="48" alt=""></td>
<td valign="top">

**Vendas, lucro e estoque**

> *"Como foram as vendas esse mês comparado ao anterior?"*
> *"Por que meu lucro caiu se faturei mais?"*
> *"O que preciso comprar agora?"*
> *"Esse produto ficou sem estoque? A venda caiu por estoque ou por posição?"*
> *"Quanto a Amazon vai me repassar e quando?"*

GMV, ticket, devoluções, cascata de lucro (MC1 → MC2 → MC3) com tarifas abertas por tipo, pedido a pedido para bater com o ERP, saúde do estoque, plano de reposição (com a cobertura do Experimente o FBA), histórico diário de estoque e ranking, sessões e conversão por produto, repasses.

</td>
</tr>
<tr>
<td valign="top"><img src="./assets/app-performance.svg" width="48" alt=""></td>
<td valign="top">

**Amazon Ads**

> *"Quais campanhas gastam sem vender?"*
> *"Negative os termos que gastaram mais de R$ 50 sem venda."*
> *"Crie uma campanha exata para este SKU com estas palavras."*
> *"O que o Scout AI sugeriu esta semana? Aprove as de lance."*

ACoS, ROAS e evolução diária por conta, portfólio, campanha, termo e palavra-chave — e 19 ações: pausar, orçamento, lances, negativação, campanhas, grupos, portfólios e a fila de propostas do Scout AI.

</td>
</tr>
<tr>
<td valign="top"><img src="./assets/app-repricer.svg" width="48" alt=""></td>
<td valign="top">

**Preço e Repricer** — Amazon e Mercado Livre

> *"Por que o preço desse SKU não para de cair?"*
> *"Trave estes 300 SKUs no preço atual até segunda."*
> *"O custo desse produto subiu para R$ 42; atualize e recalcule o mínimo."*

Saúde do Repricer, o porquê de cada mudança de preço e as ações: preço, mínimo e máximo de até 500 anúncios de uma vez, custo e margem mínima, ligar/desligar e trocar a estratégia.

</td>
</tr>
<tr>
<td valign="top"><img src="./assets/app-scout.svg" width="48" alt=""></td>
<td valign="top">

**Anúncios e cadastro**

> *"Quais anúncios estão com problema? O que corrijo primeiro?"*
> *"Melhore o título e os tópicos deste anúncio."*
> *"Quero vender na Amazon esta garrafa que já vendo no ML."*
> *"Ache produtos de Casa com BSR abaixo de 10 mil."*

Diagnóstico do anúncio pela visão da Amazon (inclusive conteúdo A+), edição com prévia, oferta em produto existente, anúncio novo com variações — trazendo ficha, EAN e fotos do Mercado Livre sem redigitar — além de busca no catálogo, calculadora de tarifas e saúde da conta.

</td>
</tr>
</table>

## Você confirma, ele executa

26 dos 58 comandos **mudam algo de verdade** na Amazon ou no Mercado Livre. Todos seguem o mesmo contrato:

1. **Simula primeiro.** O agente mostra o antes e o depois — lance de hoje → lance novo, preço atual → preço proposto, a validação da Amazon para o anúncio — sem mudar nada.
2. **Só aplica com o seu "pode".** Um "pode subir o lance" solto não vale: você confirma aquele valor, naquela campanha.
3. **Tem freio.** Em Ads, mudança gradual (orçamento até 30%, lance até 50% por vez), faixas de segurança, intervalo entre mudanças e teto diário. No Repricer, o preço nunca fica abaixo do mínimo que protege a sua margem.
4. **Fica registrado.** Tudo aparece em **Atividades**, e as ações do Repricer devolvem o comando que desfaz.

O Radar Scout **lê** o seu estoque e nunca escreve quantidade — isso continua com o seu ERP.

## Comece em 1 minuto

Você precisa de uma conta no [Radar Scout](https://www.radarscout.com.br/?utm_source=github&utm_medium=referral&utm_campaign=radarscout_plugin&utm_content=install_account) com a Amazon ou o Mercado Livre conectado. **[Teste grátis por 14 dias →](https://www.radarscout.com.br/?utm_source=github&utm_medium=referral&utm_campaign=radarscout_plugin&utm_content=install_trial)**

<details open>
<summary><b>ChatGPT</b></summary>

O Radar Scout está na [loja oficial de plugins do ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6abd2a9df4c08191b1aabbc66c943dae): abra, clique em instalar e entre com a sua conta Radar Scout. Sem modo desenvolvedor e sem colar endereço.
</details>

<details open>
<summary><b>Claude (claude.ai e Claude Desktop)</b></summary>

Settings → **Connectors** → **+** → nome `radarscout`, URL:

```
https://mcp.radarscout.com.br/mcp
```

Conectores adicionados no claude.ai aparecem sozinhos no Claude Code.
</details>

<details open>
<summary><b>Claude Code — plugin completo (conector + 15 skills)</b></summary>

```bash
/plugin marketplace add radarscout/radarscout-plugin
/plugin install radarscout@radarscout
```

Só o conector: `claude mcp add --transport http radarscout https://mcp.radarscout.com.br/mcp`
</details>

<details>
<summary><b>Cursor</b> — <code>.cursor/mcp.json</code></summary>

```jsonc
{ "mcpServers": { "radarscout": { "url": "https://mcp.radarscout.com.br/mcp" } } }
```
</details>

<details>
<summary><b>Windsurf / Devin Desktop</b> — <code>~/.codeium/windsurf/mcp_config.json</code></summary>

```jsonc
{ "mcpServers": { "radarscout": { "serverUrl": "https://mcp.radarscout.com.br/mcp" } } }
```
</details>

<details>
<summary><b>VS Code Copilot</b> — <code>.vscode/mcp.json</code></summary>

```jsonc
{ "servers": { "radarscout": { "type": "http", "url": "https://mcp.radarscout.com.br/mcp" } } }
```
</details>

<details>
<summary><b>Skills em qualquer agente</b> — <a href="https://www.skills.sh">skills.sh</a></summary>

```bash
# todas as skills
npx skills add radarscout/radarscout-plugin

# só algumas, num agente específico, sem perguntas
npx skills add radarscout/radarscout-plugin --skill vendas --skill lucro -a claude-code -y

# experimentar uma sem instalar
npx skills use radarscout/radarscout-plugin@relatorio | claude
```

> `npx skills` instala **só as skills**. Configure o conector `radarscout` à parte (acima) — sem ele as skills não têm de onde ler os dados.
</details>

No primeiro uso o agente pede para você entrar na sua conta Radar Scout (no Claude Code: comando `/mcp`). Cada pessoa vê **só as próprias contas**, e o que cada uma acessa depende dos apps da assinatura (Radar, Analytics, Repricer, Performance). Em preview, Analytics e Performance respondem com o histórico que já está na plataforma; ações exigem o app ativo.

## As 15 skills

As skills ensinam o agente a usar os comandos como um analista faria: em que ordem consultar, o que destacar, quando avisar e o que **nunca** fazer sem confirmação.

| Skill | Para quê |
| --- | --- |
| `radarscout:inicio` | Conecta a conta e descobre qual usar |
| `radarscout:vendas` | GMV, ticket, devoluções, campeões, pedido a pedido e tráfego por produto |
| `radarscout:lucro` | Cascata MC1 → MC3, tarifas por tipo, CMV e tarifa ainda estimada |
| `radarscout:repasses` | Quando e quanto vai cair na conta |
| `radarscout:ofertas` | Seus SKUs: estoque, Buy Box, plano de reposição, cobertura do Experimente o FBA e histórico diário |
| `radarscout:repricer` | Saúde do Repricer e "por que o preço mudou" |
| `radarscout:acoes-repricer` | Preço, mínimo/máximo em lote, custo, margem e regra — com prévia |
| `radarscout:ads` | Performance de Amazon Ads: conta, portfólio, campanha, termo e lance |
| `radarscout:acoes-ads` | Pausar, lances, orçamento, negativar, criar campanha e revisar propostas |
| `radarscout:anuncios` | Diagnóstico e qualidade do anúncio, A+ e edição com prévia |
| `radarscout:cadastro` | Oferta em produto existente, anúncio novo com variações, ML → Amazon |
| `radarscout:produtos` | Busca no catálogo e watchlist de Buy Box |
| `radarscout:calculadora` | Tarifas, lucro e ROI de um preço; vendas estimadas por BSR |
| `radarscout:relatorio` | Briefing diário ou semanal do negócio |
| `radarscout:glossario` | Explica PMI, MC3, Modo Seguro, repasse… |

## Os 58 comandos

Você não precisa decorar nada: pergunte em português e o agente escolhe. A descrição completa, com exemplos, está em [docs.radarscout.com.br/docs/ai-assistant/tools](https://docs.radarscout.com.br/docs/ai-assistant/tools?utm_source=github&utm_medium=referral&utm_campaign=radarscout_plugin&utm_content=commands_docs).

<details>
<summary><b>Leitura (32)</b></summary>

| Assunto | Comandos |
| --- | --- |
| Identidade e conexão | `radarscout_whoami`, `radarscout_connect_amazon_sp_api` |
| Produtos e catálogo | `radarscout_search_products`, `radarscout_get_product_details`, `radarscout_list_top_products`, `radarscout_list_tracked_products`, `radarscout_estimate_sales_from_bsr` |
| Suas ofertas e estoque | `radarscout_list_seller_offers`, `radarscout_get_seller_offer`, `radarscout_get_inventory_health`, `radarscout_build_replenishment_plan`, `radarscout_list_stock_history`, `radarscout_get_account_health` |
| Financeiro | `radarscout_get_sales_overview`, `radarscout_get_profit_waterfall`, `radarscout_get_settlement_summary`, `radarscout_list_orders`, `radarscout_get_sales_traffic_by_item`, `radarscout_calculate_fees` |
| Anúncios no catálogo | `radarscout_check_listing`, `radarscout_list_listing_problems`, `radarscout_get_listing_requirements` |
| Amazon Ads | `radarscout_get_ads_overview`, `radarscout_list_ads_daily_performance`, `radarscout_list_ad_campaigns`, `radarscout_list_ad_bids`, `radarscout_list_search_terms`, `radarscout_list_ads_proposals` |
| Repricer | `radarscout_get_repricer_summary`, `radarscout_list_repricer_activity`, `radarscout_explain_price_change` |
| Conceitos | `radarscout_explain_concept` |

</details>

<details>
<summary><b>Ações (26) — simulam primeiro, aplicam só com a sua confirmação</b></summary>

| Assunto | Comandos |
| --- | --- |
| Repricer | `radarscout_update_price`, `radarscout_update_price_bounds` (até 500 anúncios), `radarscout_update_product_cost_and_margin`, `radarscout_set_repricer_rule` |
| Cadastro e anúncio | `radarscout_create_offer`, `radarscout_create_listing` (com variações), `radarscout_update_listing` |
| Ads — campanha | `radarscout_pause_campaign`, `radarscout_resume_campaign`, `radarscout_update_campaign_budget`, `radarscout_archive_campaign` (sem volta; pede confirmação a mais) |
| Ads — estrutura | `radarscout_create_campaign_structure`, `radarscout_create_portfolio`, `radarscout_create_ad_group`, `radarscout_add_keywords`, `radarscout_add_targets`, `radarscout_add_product_ads` |
| Ads — lances e estado | `radarscout_update_keyword_bid`, `radarscout_update_target_bid`, `radarscout_update_ad_group_default_bid`, `radarscout_update_keyword_state`, `radarscout_update_target_state` |
| Ads — negativação | `radarscout_create_negative_keyword`, `radarscout_create_negative_target` |
| Ads — propostas do Scout AI | `radarscout_approve_ads_proposal`, `radarscout_reject_ads_proposal` |

</details>

<details>
<summary><b>Amazon e Mercado Livre — o que vale para cada um</b></summary>

| | Amazon | Mercado Livre |
| --- | :---: | :---: |
| Vendas, pedidos e lucro (MC1–MC3) | ✓ | ✓ |
| Ofertas, estoque, plano de reposição e histórico | ✓ | ✓ |
| Repricer — leitura e ações | ✓ | ✓ |
| Leitura do anúncio | ✓ | ✓ |
| Repasses, tráfego por produto, saúde da conta | ✓ | — |
| Anúncios com problema, cadastro e edição | ✓ | — |
| Amazon Ads | ✓ | — |

</details>

---

<p align="center">
  <a href="https://www.radarscout.com.br/?utm_source=github&utm_medium=referral&utm_campaign=radarscout_plugin&utm_content=footer_site">radarscout.com.br</a> ·
  <a href="https://docs.radarscout.com.br/?utm_source=github&utm_medium=referral&utm_campaign=radarscout_plugin&utm_content=footer_docs">Documentação</a> ·
  <a href="mailto:suporte@radarscout.com.br">suporte@radarscout.com.br</a> ·
  Licença <a href="./LICENSE">MIT</a>
</p>
