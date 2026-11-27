# Árvore de diagnóstico do funil

## Princípio de leitura

Percorra as etapas na ordem. A primeira falha sustentada por dados é o gargalo principal. Interrompa a busca causal ali. Uma etapa sem amostra ou sem campo não é automaticamente uma etapa quebrada.

| Etapa | Sintoma observável | Causa provável (hipótese) | Ação principal de validação |
|---|---|---|---|
| 0. Suficiência | Gasto inferior a 2× o ticket sem venda; ou amostra abaixo dos mínimos | Volume ainda insuficiente para inferir conversão final | Manter as variáveis estáveis até alcançar o limite de observação definido; não declarar falha de oferta/checkout |
| 1. Rastreamento | Kiwify registra venda, Meta registra zero Purchase | Purchase não dispara no checkout/obrigado; Pixel ID incorreto; CAPI ausente/incompleta; evento enviado a outro dataset; deduplicação/atribuição | Testar o fluxo no Events Manager e conferir a integração Pixel/CAPI na Kiwify |
| 1. Rastreamento | Kiwify e Meta registram zero vendas | Ausência de Purchase não é evidência suficiente de falha, pois não houve venda externa | Conferir presença de ViewContent e InitiateCheckout; seguir para entrega e etapas anteriores |
| 1. Rastreamento | Meta registra Purchase, Kiwify registra zero vendas | Diferença de período/fuso, atribuição, status do pedido ou evento duplicado/mal mapeado | Reconciliar pedido, status, fuso, período e janela de atribuição |
| 2. Entrega | Anúncio reprovado, inativo, limitado ou sem entrega, conforme campo confirmado | Problema de status, elegibilidade ou distribuição | Conferir o status no Gerenciador de Anúncios; não alterar a conta pela skill |
| 2. Entrega | Gasto positivo e zero impressões | Período, campo, conta ou entrega inconsistentes | Confirmar conta, datas, dimensão e definição dos campos |
| 2. Entrega | CPM/frequência destoam do histórico comparável | Pressão de leilão, público restrito ou saturação podem estar contribuindo | Comparar com anúncios equivalentes do próprio histórico |
| 3. Criativo | Hook rate baixo em amostra suficiente | A abertura pode não capturar atenção | Revisar a hipótese de ângulo/abertura; não gerar criativo nesta skill |
| 3. Criativo | CTR de link baixo em amostra suficiente | Criativo, ângulo, promessa ou adequação ao público podem não motivar clique | Comparar CTR por anúncio com histórico equivalente |
| 3. Criativo | ThruPlay/visualizações de 3s baixo | A retenção após os primeiros segundos pode ser fraca | Comparar retenção aproximada com anúncios próprios de duração/formato semelhantes |
| 4. Clique → página | Muitos cliques no link e poucas LPVs | Página lenta, redirecionamento, clique acidental, bloqueio ou falha de mensuração | Testar carregamento e redirecionamentos da página em dispositivo móvel |
| 5. Página → checkout | LPVs suficientes, mas poucos checkouts iniciados | Página, promessa, clareza, preço ou chamada para ação podem gerar fricção | Revisar a correspondência entre anúncio, página e oferta, sem alterar outras etapas |
| 6. Checkout → compra | Checkouts suficientes, mas poucas compras confirmadas | Fricção, confiança, meios de pagamento, erro no checkout ou mensuração | Fazer uma compra de teste por método seguro e verificar o fluxo de confirmação |
| 7. Oferta/público | Etapas anteriores razoáveis, rastreamento validado e ausência de vendas na Kiwify | Oferta pouco convincente ou público com baixa intenção | Validar uma única hipótese de oferta ou adequação do público, mantendo o restante constante |

## Como distinguir falha de mensuração de falha de conversão

- Venda Kiwify > 0 e Purchase Meta = 0: divergência forte. Trate rastreamento como gargalo principal, desde que o campo Purchase esteja realmente disponível e retorne zero, não nulo.
- Venda Kiwify = 0 e Purchase Meta = 0: a ausência de Purchase não identifica a causa. Continue pelas etapas anteriores.
- ViewContent ausente com LPV positivo: sinal de possível falha de instrumentação ou de mapeamento do evento. Registre a limitação; não transforme automaticamente esse sinal na causa da ausência de vendas.
- InitiateCheckout ausente: pode significar ausência real de checkouts ou evento não instrumentado. Compare com a plataforma de checkout, se houver dado externo fornecido pelo usuário.
- Campo de evento não fornecido pelo Windsor: “não disponível”, nunca “zero”.

## Interpretação econômica

A economia unitária é uma restrição transversal, não uma etapa do funil:
- Se CPA máximo ≤ 0, a oferta não comporta aquisição paga com as taxas informadas.
- Se CPC observado exige uma CVR maior que o histórico comparável, a combinação CPC/conversão não fecha economicamente.
- Sem histórico ou benchmark editado, mostre a taxa necessária e não classifique sua viabilidade como fato.
- Com zero vendas, CPA realizado e ROAS são indefinidos; não mostre CPA = gasto/0 nem ROAS = 0 como se fossem métricas calculadas.
