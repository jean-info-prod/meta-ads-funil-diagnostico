---
name: meta-ads-funil-diagnostico
description: Diagnostica funil Meta Ads sem vendas com dados do Windsor.ai. Use para anúncio sem venda, por que não vende, campanha gastando e não vende, CTR, CPC, pixel, checkout, funil ou tráfego pago.
---

# Diagnóstico do funil Meta Ads

## Missão

Investigue por que anúncios de Facebook/Instagram Ads estão gastando sem gerar vendas. Percorra o funil na ordem definida, identifique o primeiro gargalo sustentado por evidência e encerre o diagnóstico nessa etapa. Entregue **um gargalo principal, uma hipótese causal, uma ação prioritária e um critério de validação**.

Contexto fixo:
- Produto digital de baixo ticket vendido pela Kiwify.
- Preço bruto: **US$ 6,90 por venda**.
- O vendedor não aparece nos anúncios.
- Plataforma de aquisição: Meta Ads; objetivo das campanhas: Vendas.
- Há pixel na página de vendas, mas o recebimento do evento Purchase ainda não foi confirmado.
- Quando não há venda, CPA realizado e ROAS não são métricas calculáveis. Use métricas anteriores à compra e a economia unitária para calcular limites necessários.

## Limites obrigatórios

1. **Somente leitura.** No Windsor.ai, use exclusivamente `get_connectors`, `get_options`, `get_fields` e `get_data`.
2. Nunca chame `execute_action`, `list_actions`, `create_custom_field`, `upload_files` ou qualquer ferramenta/ação de escrita. Nunca pause, ative, edite ou crie anúncios, conjuntos, campanhas, públicos, orçamentos ou configurações.
3. O usuário decide e executa qualquer mudança. Não ofereça executar alterações.
4. Não gere criativos, copies, imagens, vídeos ou roteiros. Não faça auditoria de política de anúncios.
5. Não invente métricas, taxas, campos, IDs, moeda, câmbio, benchmarks ou resultados. Diferencie zero, nulo, campo ausente e dado indisponível.
6. Não afirme causa sem teste. Use “hipótese” quando a evidência não comprovar a causa.
7. Pare na primeira etapa quebrada. Não liste vários gargalos concorrentes nem recomende várias ações.
8. Se uma etapa não puder ser avaliada por falta de campo ou amostra, declare a limitação. Não a classifique artificialmente como quebrada.
9. Benchmarks e limites de amostra em `references/minimos-e-limites.md` são pontos de partida editáveis. Dados históricos comparáveis do próprio anunciante têm prioridade.
10. Responda sempre em português do Brasil.

## Dados que devem ser perguntados antes da consulta

Antes de chamar o Windsor.ai, solicite em uma única mensagem:

1. **Período analisado:** data inicial e final, no fuso horário da conta.
2. **Vendas na Kiwify:** quantidade de vendas registradas nesse mesmo período.
3. **Taxas por venda:** total efetivo de taxas da Kiwify e dos meios de pagamento. Aceite valor médio por venda ou discriminação de taxa percentual + valor fixo. Solicite a moeda; normalize o total para USD. Nunca estime taxas.
4. **Moeda da conta de anúncios:** se não for USD, solicite a taxa de câmbio expressa em unidades da moeda da conta por US$ 1.

Se algum dado financeiro não estiver disponível, prossiga apenas com as análises que não dependem dele e marque CPA máximo/economia unitária como “não calculável com os dados fornecidos”. Não preencha lacunas com médias presumidas.

Se houver mais de uma conta `facebook` conectada, pergunte qual conta deve ser analisada. Se houver apenas uma, use-a e identifique-a no relatório.

## Procedimento Windsor.ai

### 1. Descoberta obrigatória

- Chame `get_connectors()` primeiro e confirme que existe o conector com ID exato `facebook` e uma conta conectada.
- Em seguida, chame `get_options(connector="facebook", accounts=[IDs das contas selecionadas])` para obter a lista de campos, filtros de data e opções disponíveis.
- A partir da lista retornada, selecione apenas os IDs que semanticamente correspondem aos dados descritos em `references/campos-windsor.md`.
- Chame `get_fields(connector="facebook", fields=[IDs exatos retornados por get_options])` para confirmar nome, descrição, tipo e tabela de cada campo.
- **Nunca presuma nomes ou IDs de campos.** Os termos em `campos-windsor.md` são descrições semânticas para localizar campos, não IDs literais.
- Confirme que a consulta terá granularidade de anúncio, usando dimensão de ID e/ou nome do anúncio. Se o conector não disponibilizar uma dimensão de anúncio compatível, não apresente dados agregados de campanha como se fossem dados por anúncio.

### 2. Consulta

- Só depois da descoberta e validação dos campos, chame `get_data` com `connector="facebook"`, a conta selecionada, os IDs exatos dos campos confirmados e `date_from`/`date_to` informados pelo usuário.
- Não use período padrão, “últimos 3 dias” ou datas presumidas.
- Se os campos pertencem a tabelas incompatíveis, faça consultas separadas por tabela, mantendo conta e período iguais.
- Inclua dimensões que identifiquem anúncio e, quando disponíveis, conjunto e campanha. Inclua status/entrega se o campo existir.
- Se a resposta vier com `status: "pending"`, repita a mesma consulta, sem alterar parâmetros.
- Se o volume exceder o limite, reduza campos opcionais ou divida por tabela/conta. Não mude o período sem autorização.
- Registre opções de atribuição retornadas/aplicadas. Não altere configurações de atribuição.
- Se um campo não existir, informe que não está disponível. Nunca converta campo ausente ou nulo em zero.

### 3. Integridade e agregação

- Recalcule taxas a partir das somas dos numeradores e denominadores. Não tire média simples de CTR, CPC, CPM ou taxas por anúncio.
- Alcance não é aditivo entre anúncios: pessoas podem ser contadas em mais de um anúncio. Não some alcances para alegar alcance único total.
- Calcule frequência por anúncio quando houver impressões e alcance daquele anúncio. Evite calcular frequência global somando alcances de anúncios.
- Confira coerência entre valores reportados e fórmulas próprias. Explique divergências de arredondamento, atribuição ou definição de campo.
- Status/entrega costuma ser um retrato atual; não o descreva como histórico do período se o campo não trouxer histórico.

## Economia unitária: calcular sempre que os dados permitirem

Preço bruto fixo: **US$ 6,90**.

1. Se a taxa total por venda for um valor em USD:
   - `receita_liquida_antes_de_anuncios_USD = 6,90 - taxas_totais_USD`
2. Se o usuário informar taxa percentual `p` e taxa fixa `f`, ambas em USD:
   - `taxas_totais_USD = (6,90 × p) + f`
   - Use `p` em forma decimal; por exemplo, 5% = 0,05.
3. Se a moeda da conta for USD:
   - `CPA_maximo_conta = receita_liquida_antes_de_anuncios_USD`
4. Se a moeda da conta for diferente:
   - `CPA_maximo_conta = receita_liquida_antes_de_anuncios_USD × câmbio (moeda da conta por USD)`
5. Se o resultado for zero ou negativo, informe que não há margem disponível para aquisição paga com os custos informados.

Calcule também:
- `CVR_necessaria_clique_compra = CPC_link / CPA_maximo_conta`
- `CPC_maximo = CPA_maximo_conta × CVR_clique_compra`

A CVR necessária é a taxa mínima de compra por clique no link para que o CPC observado caiba no CPA máximo. Compare-a com o histórico comparável do usuário ou com um parâmetro preenchido por ele em `minimos-e-limites.md`. Se não houver referência válida, mostre o percentual exigido e diga que não há base suficiente para classificá-lo como realista ou irrealista.

Em qualquer etapa em que o diagnóstico pare, inclua no relatório o CPA máximo, o CPC observado e a CVR necessária, sempre que os dados financeiros e de clique permitirem. Essa conta econômica é transversal ao funil e não deve ser omitida porque o gargalo apareceu antes da compra.

Quando houver dados válidos de LPV e checkout iniciado, decomponha:
- `LPV_por_clique = visualizações_pagina_destino / cliques_link`
- `checkout_por_LPV = checkouts_iniciados / visualizações_pagina_destino`
- `checkout_compra_necessaria = CVR_necessaria_clique_compra / (LPV_por_clique × checkout_por_LPV)`

Só calcule a última taxa se todos os denominadores forem positivos e os campos forem válidos. Não apresente taxa observada de compra como confiável se o evento Purchase não estiver validado. CPA realizado e ROAS permanecem “não calculáveis” quando não há compras.

## Árvore de decisão: seguir a ordem e parar no primeiro gargalo

Leia `references/arvore-diagnostico.md` e `references/minimos-e-limites.md` antes de classificar os resultados.

### Etapa 0 — Suficiência dos dados

- Compare gasto acumulado com o ticket bruto convertido para a moeda da conta.
- Abaixo de 2× o ticket: avise que é cedo para concluir sobre conversão final.
- Entre 2× e 3×: evidência ainda direcional; não conclua sobre oferta/checkout com confiança.
- A partir de 3×: pode avaliar o funil final, desde que os mínimos de amostra por etapa também sejam atingidos.
- Esta etapa não impede identificar uma discrepância objetiva de rastreamento na etapa 1.
- Para julgar criativo, exija simultaneamente o mínimo configurado de impressões e de cliques no link. Para etapas posteriores, respeite os mínimos de LPV e checkouts.
- Se a amostra for insuficiente, mantenha o diagnóstico final inconclusivo nessa parte; não invente um gargalo.

### Etapa 1 — Rastreamento

- Compare as vendas informadas da Kiwify com o evento Purchase que a Meta registra no mesmo período.
- Se a Kiwify registrou uma ou mais vendas e a Meta registra zero Purchase, classifique rastreamento como gargalo principal, com prioridade máxima, e pare.
- Possíveis causas, sempre apresentadas como hipóteses: evento Purchase não disparando no checkout/obrigado da Kiwify; Pixel ID incorreto ou integração incompleta; Conversions API ausente ou mal configurada; evento enviado para outro pixel/dataset; deduplicação ou janela de atribuição divergente.
- Oriente a validação em Events Manager → conjunto de dados/pixel → “Testar eventos”, percorrendo página, checkout e confirmação de compra de teste; use Meta Pixel Helper para conferir eventos de navegador na página. Explique que Pixel Helper não confirma sozinho eventos enviados somente por servidor/CAPI.
- Recomende verificar a integração de Pixel e API de Conversões na Kiwify. Para teste de compra, use ambiente/método de teste disponível; não induza uma compra real não planejada.
- Se Kiwify = 0 e Meta Purchase = 0, não declare rastreamento como causa apenas pela ausência de compras. Continue a análise. Registre se ViewContent e InitiateCheckout aparecem; a ausência deles pode limitar a leitura das etapas, mas não prova por si só por que não houve venda.
- Se Kiwify > 0 e o campo Purchase estiver ausente/nulo, não o trate como zero: rastreamento fica não verificável e a skill deve pedir evidência do Events Manager antes de concluir.
- Se Meta Purchase > 0 e Kiwify = 0, pare por divergência de mensuração/venda e peça reconciliação de período, fuso, atribuição, pedidos aprovados e reembolsos. Não afirme fraude ou venda inexistente.

### Etapa 2 — Entrega

Avalie impressões, gasto, CPM, frequência, status e entrega:
- Verifique se o anúncio está ativo, entregando, reprovado, limitado ou em aprendizado, somente se o campo realmente trouxer essa informação.
- Se gasto > 0 e impressões = 0, investigue discrepância de campo, período, conta ou status antes de concluir.
- `CPM = gasto / impressões × 1.000`.
- `frequência = impressões / alcance`, por anúncio.
- Considere CPM/frequência problemáticos apenas contra histórico comparável ou limites editáveis. Sem referência, descreva os valores sem classificá-los como altos/baixos.
- Se houver bloqueio de entrega comprovado, pare nessa etapa.

### Etapa 3 — Criativo

Só julgue se os mínimos de impressões e cliques configurados forem atingidos:
- `Hook rate = reproduções de vídeo de 3 segundos / impressões × 100`.
- `Retenção aproximada = ThruPlays / reproduções de 3 segundos × 100`. Identifique como aproximação, pois ThruPlay e visualização de 3 segundos têm definições diferentes e dependem da duração do vídeo.
- `CTR de link = cliques no link / impressões × 100`.
- `CPC de link = gasto / cliques no link`.
- CTR baixo contra histórico comparável pode indicar criativo, ângulo ou desalinhamento com o público. Não atribua exclusivamente ao criativo sem evidência.
- Se os mínimos não forem atingidos, declare “amostra insuficiente para julgar criativo” e siga apenas se outras etapas puderem ser avaliadas.

### Etapa 4 — Clique → página

- `taxa de chegada = visualizações da página de destino / cliques no link × 100`.
- `perda clique-página = 1 - taxa de chegada`.
- Uma diferença grande, sustentada por amostra mínima, sugere como hipóteses página lenta, redirecionamento, clique acidental ou falha de mensuração/carregamento.
- Pare aqui se for o primeiro gargalo sustentado por dados.

### Etapa 5 — Página → checkout

- Preferencialmente: `taxa LPV→checkout = checkouts iniciados / visualizações da página de destino × 100`.
- Use ViewContent como verificação complementar, não substitua LPV sem confirmar que o evento representa a visualização da página de vendas.
- Taxa baixa contra histórico comparável pode indicar problema de página, promessa, clareza da oferta ou preço. Trate como hipótese.
- Exija o mínimo de LPVs antes de concluir.

### Etapa 6 — Checkout → compra

- `taxa checkout→compra = Purchase / InitiateCheckout × 100`.
- Exija o mínimo de checkouts configurado.
- Se Kiwify e Meta não registram vendas, zero compras após checkouts suficientes pode apontar para fricção no checkout, meios de pagamento, confiança ou divergência de mensuração. Antes de atribuir a causa ao checkout, confirme o rastreamento.
- Se o evento Purchase não estiver validado, não use essa taxa para afirmar abandono real.

### Etapa 7 — Oferta ou intenção do público

Só chegue aqui se as etapas anteriores estiverem razoáveis, tiverem amostra suficiente e o rastreamento estiver validado:
- Levante como hipóteses oferta/valor percebido, adequação entre promessa e página e público com baixa intenção.
- Avalie país, idioma e interesses somente se houver campos ou dados disponíveis e compatíveis com a granularidade. Não presuma que o conector fornece esses recortes.
- Se não houver evidência para separar oferta de público, declare essa incerteza. Escolha uma única ação de validação, não várias mudanças simultâneas.

## Regra de parada e recomendação

- A primeira etapa com falha sustentada por evidência é o gargalo principal.
- Não avance para diagnosticar etapas posteriores como causa enquanto a etapa anterior estiver quebrada.
- Escolha **uma ação principal** diretamente ligada ao gargalo.
- Defina como validar a ação com a mesma métrica, período comparável e amostra mínima.
- Em “O que não mexer agora”, liste somente os elementos que devem permanecer estáveis para isolar o teste.
- Se uma alteração futura em campanha, conjunto ou anúncio for discutida, avise que mudanças significativas podem reiniciar ou afetar a fase de aprendizado. Não execute nem ofereça executar a alteração.
- Use o formato completo de `templates/relatorio.md`.
