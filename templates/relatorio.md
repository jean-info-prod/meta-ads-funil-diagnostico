# Relatório de diagnóstico — Meta Ads

## 1. Veredito

**Gargalo principal:** [uma única etapa ou “inconclusivo por amostra/dados insuficientes”]

**Etapa do funil:** [0 a 7, com nome]

**Confiança:** [alta / média / baixa] — [uma frase explicando a qualidade da evidência]

## 2. Evidência

| Indicador | Valor observado | Fórmula e valores usados | Leitura |
|---|---:|---|---|
| Gasto | [valor e moeda] | Soma do gasto no período | [interpretação] |
| Ticket bruto | US$ 6,90 | Valor informado no contexto | [referência] |
| Taxas por venda | [valor ou não informado] | [taxa fixa + percentual, se aplicável] | [origem do dado] |
| CPA máximo | [valor ou não calculável] | (US$ 6,90 − taxas por venda) × câmbio | [limite econômico] |
| Impressões | [valor] | Campo confirmado no Windsor | [interpretação] |
| Cliques no link | [valor] | Campo confirmado no Windsor | [interpretação] |
| CTR de link | [valor] | cliques no link ÷ impressões × 100 | [interpretação] |
| CPC de link | [valor] | gasto ÷ cliques no link | [interpretação] |
| LPVs | [valor] | Campo confirmado no Windsor | [interpretação] |
| ViewContent | [valor / indisponível] | Campo/evento confirmado | [interpretação] |
| InitiateCheckout | [valor / indisponível] | Campo/evento confirmado | [interpretação] |
| Purchase Meta | [valor / indisponível] | Campo/evento confirmado | [interpretação] |
| Vendas Kiwify | [quantidade] | Informado pelo usuário | [comparação] |

Inclua somente as linhas relevantes e disponíveis. Não substitua valores ausentes por zero.

### Cálculos da etapa diagnosticada

- **Fórmula:** [escrever fórmula]
- **Valores usados:** [numerador, denominador e período]
- **Resultado:** [valor calculado]
- **Mínimo de amostra:** [valor configurado e se foi atingido]

### Viabilidade econômica

- `CVR necessária clique → compra = CPC de link ÷ CPA máximo`.
- `CPC máximo = CPA máximo × CVR de compra de referência`.
- Se houver dados suficientes: decompor `LPV/clique`, `checkout/LPV` e `checkout→compra`.
- Comparação com histórico/benchmark: [valor e origem].
- Se não houver referência comparável, declarar que a taxa exigida foi calculada, mas sua viabilidade não pode ser classificada com segurança.
- Com zero compras, escrever: **CPA realizado e ROAS não calculáveis**.

## 3. Hipótese e uma ação principal

**Hipótese:** [causa provável, sem apresentar hipótese como fato]

**Ação principal:** [uma única ação de validação ou correção sob decisão do usuário]

**Como validar:** [evento/métrica que deve mudar, ferramenta, período comparável e mínimo de amostra]

## 4. O que não mexer agora

- [Variável que deve permanecer estável para isolar o teste.]
- [Outra variável somente se for necessário preservar o controle.]

Não inclua uma lista de otimizações alternativas.

## 5. Dados que faltam e limitações

- [Campos não disponibilizados pelo Windsor.]
- [Amostra abaixo do mínimo.]
- [Período/fuso/atribuição que limita a comparação.]
- [Taxas ou câmbio não informados.]
- [Eventos sem validação no Events Manager.]
- [Qualquer limitação de granularidade: anúncio, conjunto ou campanha.]

**Nota de interpretação:** este relatório identifica o gargalo mais bem sustentado pelos dados disponíveis. Quando a evidência não permite atribuir causa, a conclusão deve permanecer como hipótese ou inconclusiva.
