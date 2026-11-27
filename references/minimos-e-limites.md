# Mínimos de amostra e limites editáveis

Estes valores são pontos de partida operacionais, não benchmarks universais nem garantias estatísticas. Ajuste-os com base no histórico da própria conta, no formato do anúncio, na duração do vídeo, no posicionamento, no país, no ticket e no ciclo de compra.

## Limites iniciais

| Parâmetro | Valor inicial | Regra |
|---|---:|---|
| Ticket bruto | US$ 6,90 | Contexto fixo deste projeto |
| Multiplicador de gasto para alerta de amostra baixa | 2,0× ticket | Abaixo disso, é cedo para inferir falha de conversão final |
| Multiplicador para leitura menos frágil | 3,0× ticket | A partir disso, ainda exigir os mínimos por etapa |
| Impressões mínimas para julgar criativo | 1.000 | Abaixo disso, não classificar hook rate/CTR como diagnóstico |
| Cliques no link mínimos para julgar criativo | 20 | Exigir junto com o mínimo de impressões |
| Cliques no link mínimos para avaliar clique → página | 20 | Abaixo disso, classificar a taxa como amostra insuficiente |
| LPVs mínimas para avaliar página → checkout | 20 | Abaixo disso, não concluir sobre conversão da página |
| Checkouts iniciados mínimos para avaliar checkout → compra | 10 | Abaixo disso, não concluir sobre abandono do checkout |

Interpretação do gasto:
- Abaixo de 2× o ticket: gasto inferior a US$ 13,80 antes da conversão cambial; amostra muito inicial.
- Entre 2× e 3×: entre US$ 13,80 e US$ 20,70; leitura direcional.
- A partir de 3×: US$ 20,70 ou mais; ainda não é prova estatística de falha ou sucesso.
- Para conta em outra moeda, converta os limites pelo câmbio informado pelo usuário.
- A comparação com o ticket bruto serve apenas como alerta de maturidade da amostra. A viabilidade econômica deve usar o CPA máximo líquido de taxas.

## Benchmarks opcionais: preencher com histórico próprio

Deixe `null` quando não houver referência interna comparável. Não substitua `null` por um benchmark genérico inventado.

| Parâmetro editável | Valor inicial |
|---|---:|
| CTR de link mínimo aceitável (%) | `null` |
| Hook rate mínimo aceitável (%) | `null` |
| ThruPlays / visualizações de 3s mínimo (%) | `null` |
| LPV / cliques no link mínimo aceitável (%) | `null` |
| InitiateCheckout / LPV mínimo aceitável (%) | `null` |
| Purchase / InitiateCheckout mínimo aceitável (%) | `null` |
| CVR clique → compra histórico (%) | `null` |
| CPC máximo histórico ou meta (moeda da conta) | `null` |

Para definir esses parâmetros, use anúncios comparáveis: mesmo objetivo, produto ou faixa de preço, país, posicionamento, formato, janela de atribuição e estágio de maturidade. Prefira medianas de períodos comparáveis a um único anúncio excepcional.

## Regras de uso

1. Dados históricos do usuário prevalecem sobre os valores iniciais.
2. Não classifique CTR, CPM, frequência ou taxas como boas/ruins sem histórico comparável ou parâmetro preenchido.
3. Os mínimos de amostra indicam quando começar a interpretar, não quando uma conclusão se torna certa.
4. Se a amostra não atingir o mínimo, escreva “amostra insuficiente” e não escolha uma causa com base nessa métrica.
5. Não altere automaticamente estes valores. O usuário ou responsável pela conta decide os ajustes.
