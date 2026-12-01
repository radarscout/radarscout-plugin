---
name: cadastro
description: "Cadastra produto na Amazon pela conversa — oferta nova num produto que já existe no catálogo, ou anúncio novo (marca própria, produto sem anúncio), inclusive família de variações por cor ou tamanho — e leva um anúncio do Mercado Livre para a Amazon sem redigitar. Diz o que a Amazon pede (tipo de produto, campos obrigatórios, código de barras, declarações), mostra a validação da Amazon antes e só cria com confirmação. Use quando o usuário quiser vender um ASIN que já existe, criar um anúncio novo, cadastrar variações, saber o que a Amazon exige para um produto ou copiar um anúncio do Mercado Livre para a Amazon."
---

# Cadastro de produto na Amazon

Duas situações, dois caminhos — descubra qual antes de qualquer coisa:

| O produto… | Caminho | Ferramenta |
| --- | --- | --- |
| **Já existe** na Amazon (tem ASIN) | Criar a **sua oferta** nele | `create_offer` |
| **Ainda não existe** (marca própria, produto novo) | Criar o **anúncio** | `get_listing_requirements` → `create_listing` |

Na dúvida, procure pelo EAN ou pelo nome com `search_products` (skill `produtos`). Criar anúncio novo para um produto que já existe gera duplicado — a Amazon não gosta.

**Conta:** exige `seller_account_id` (via `whoami` do `radarscout`), conta **Amazon** e o app **Radar** com plano ativo (`entitlements.radar`).

## A regra que não se quebra

Sem `execute:true` nada é criado: a ferramenta confere SKU livre, campos obrigatórios e a **validação da própria Amazon**. Mostre a prévia, peça confirmação, só então repita com `execute:true`.

**Pergunte, nunca suponha:** marca, código de barras (EAN), medidas e declarações (baterias, produto perigoso) são do vendedor. Nunca invente.

## Oferta em produto existente (`create_offer`)

- SKU novo num ASIN do catálogo, com preço e logística (FBA ou envio próprio).
- A simulação confere se a conta **pode vender** o produto (ou precisa de aprovação da Amazon) e o preço contra a margem (custo + tarifas). Sem custo, criar exige `confirm_without_cost:true` — avise que a margem não foi checada.
- **Envio próprio nasce com estoque 0.** A quantidade vem do Seller Central ou do sistema de gestão (ERP) do vendedor — o Radar Scout não escreve estoque.
- **FBA** pede duas declarações (baterias; produto perigoso) — pergunte.
- A oferta aparece no Radar Scout na sincronização diária e entra no Repricer **desligada**. Não há desfazer automático: encerra-se no Seller Central.

## Anúncio novo (`get_listing_requirements` → `create_listing`)

1. **Descobrir o tipo de produto:** `get_listing_requirements` com `similar_asin` (um produto parecido já à venda — o caminho mais certeiro) ou `search` (nome/palavras). Se vier `choose_product_type`, mostre os candidatos e deixe o vendedor escolher.
2. **Levantar os obrigatórios:** a resposta traz `required` (com nome em português, explicação e exemplos) e `missing`. Pergunte ao vendedor pelo **título em português**, nunca pelo nome técnico. `filled_by_radar` são campos que o Radar Scout preenche sozinho — não pergunte.
3. **Repetir até `missing` ficar vazio:** as respostas abrem campos novos (FBA pede declaração de baterias; "precisa de baterias" pede "baterias incluídas"). Chame de novo com `attributes` preenchidos.
4. **Sem EAN:** produto sem marca usa a marca "Genérico" com a declaração de isenção (a Amazon aceita em algumas categorias, como moda); marca própria precisa de isenção **aprovada** pela Amazon (pedida no Seller Central). Os avisos vêm em `notes`.
5. **Conferir o que o cliente lê:** título, tópicos e descrição — revise com o vendedor antes de criar.
6. **Simular e criar:** `create_listing` sem `execute`, mostrar a validação da Amazon, confirmar, repetir com `execute:true`. Envio próprio também nasce com estoque 0.

### Variações (cor, tamanho)

- `variation_themes` (em `get_listing_requirements`) diz quais temas o tipo aceita; vazio = o tipo não aceita variações.
- Chame `get_listing_requirements` com `variation_theme` (ex.: `COLOR`) para ver o que cada variação precisa.
- Em `create_listing`: `variation_theme`, `sku` = SKU do **pai** (não vendável), `attributes` = o que é comum, e `variants` = uma por cor/tamanho, com SKU próprio, o valor do tema (ex.: `{ color: "Azul" }`) e, quando houver, EAN, fotos e preço próprios.
- O pai vai primeiro; `family.items` traz o estado de cada item. Relate quais entraram e quais não.

## Do Mercado Livre para a Amazon

O vendedor que já vende no Mercado Livre não precisa redigitar:

1. `check_listing` no anúncio do ML (código `MLB…`, SKU ou id da oferta) — vem `meli` com ficha técnica, EAN, medidas da embalagem, fotos e variações (cada uma com SKU, EAN e fotos).
2. Ou `get_product_details` com o link de um **produto de catálogo** do ML, como modelo.
3. Com isso, siga o fluxo de anúncio novo acima, já com as respostas preenchidas — e confirme com o vendedor o que mudar (título e tópicos da Amazon seguem regras próprias).

## Quando a Amazon recusa

A mensagem e o **código** da Amazon vêm como ela escreveu — mostre assim, porque é com o código que o vendedor busca a solução ou abre caso no suporte da Amazon. A nossa explicação (`explanations`) vai **ao lado**, nunca no lugar.

## Exemplo

> **Usuário:** "Quero vender na Amazon esta garrafa que eu já vendo no ML: MLB123456."
> **Skill:** `check_listing` (MLB123456) → pega ficha, EAN e fotos; `search_products` pelo EAN → não existe na Amazon; `get_listing_requirements` com `search: "garrafa térmica"` → tipo `BOTTLE`, faltam 3 campos.
> **Resposta:** "Ela ainda não existe na Amazon, então vamos criar o anúncio. Já trouxe do Mercado Livre título, marca, EAN, medidas e 6 fotos. Faltam três respostas: **material**, **capacidade** e se vai por **FBA ou envio próprio**…"

## Cuidados

- **Produto existente = oferta**, nunca anúncio novo.
- Depois de criado, editar é com a skill `anuncios` (`update_listing`); preço é com `acoes-repricer`.
- Não prometa prazo de publicação: a Amazon processa depois do envio.
