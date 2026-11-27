# Campos do Windsor.ai: mapeamento sem presumir IDs

## Regra principal

Os nomes abaixo são **conceitos a localizar**, não IDs de campo. Nunca envie um nome presumido em `get_data`.

Fluxo obrigatório:
1. `get_connectors()` e confirmar o ID exato `facebook`.
2. `get_options(connector="facebook", accounts=[...])` para obter IDs de campos disponíveis e opções.
3. Selecionar os IDs cuja descrição corresponda aos conceitos desta referência.
4. `get_fields(connector="facebook", fields=[IDs retornados])` para validar `id`, `name`, `description`, `type` e `table`.
5. Consultar com `get_data` somente os IDs confirmados.

Se a ferramenta não disponibilizar `get_options`, não invente os campos: use somente os IDs efetivamente apresentados pelo conector e valide-os com `get_fields`.

## Dimensões necessárias para granularidade de anúncio

| Conceito | O que procurar na descrição do campo | Uso |
|---|---|---|
| ID do anúncio | Identificador único do anúncio | Chave de granularidade e reconciliação |
| Nome do anúncio | Nome do anúncio | Leitura do relatório |
| ID/nome do conjunto | Identificador/nome do ad set | Contexto do público e conjunto |
| ID/nome da campanha | Identificador/nome da campanha | Contexto da campanha |
| Status do anúncio | Status atual, status efetivo ou equivalente | Identificar ativo/inativo/reprovado, se disponível |
| Entrega | Estado/diagnóstico de entrega ou equivalente | Identificar limitação/ausência de entrega, se disponível |
| País/idioma/interesse | Recortes demográficos ou de segmentação, se expostos | Etapa 7, somente se disponíveis e compatíveis |

A consulta só pode ser chamada de “por anúncio” se incluir uma dimensão de anúncio confirmada. Se não houver dimensão de anúncio, declare a limitação e não rotule dados agregados de campanha como dados de anúncio.

## Métricas de entrega e custo

| Conceito | Definição/fórmula de conferência |
|---|---|
| Gasto | Valor gasto no período, na moeda da conta |
| Impressões | Exibições contabilizadas pela Meta |
| Alcance | Pessoas/contas alcançadas no recorte informado |
| Frequência | Impressões ÷ alcance, por anúncio |
| CPM | Gasto ÷ impressões × 1.000 |
| Cliques no link | Cliques que levam ao destino, não cliques em todos os elementos |
| CTR de link | Cliques no link ÷ impressões × 100 |
| CPC de link | Gasto ÷ cliques no link |
| Visualizações da página de destino (LPV) | Carregamentos da página de destino atribuídos pela Meta |

Não substitua cliques no link por cliques de saída, todos os cliques ou cliques únicos sem explicar a diferença. Use o conceito mais próximo confirmado na descrição do campo e identifique a definição utilizada.

## Eventos do funil

| Evento/conceito | Uso |
|---|---|
| ViewContent | Sinal de visualização de conteúdo/página, conforme mapeamento real do evento |
| InitiateCheckout | Início de checkout |
| Purchase | Compra registrada pela Meta |
| Reproduções de vídeo de 3 segundos | Numerador do hook rate |
| ThruPlays | Indicador de visualização mais profunda do vídeo |

Os eventos podem aparecer como métricas individuais, métricas de ações ou estruturas de ações com tipo/valor. Não presuma uma forma específica:
- Se houver campos separados, valide a descrição de cada um com `get_fields`.
- Se houver uma estrutura genérica de ações, inspecione o formato retornado e identifique o tipo de ação correspondente antes de somar.
- Se o conector não expuser um evento de forma inequívoca, marque-o como indisponível.
- Não confunda evento ausente, valor nulo e valor zero.
- Registre a janela/opção de atribuição efetivamente usada na consulta, quando disponível.

## Fórmulas das taxas

Calcule taxas com totais agregados, não com a média das taxas dos anúncios:

| Métrica | Fórmula |
|---|---|
| Hook rate | Reproduções de vídeo de 3s ÷ impressões × 100 |
| Retenção aproximada | ThruPlays ÷ reproduções de vídeo de 3s × 100 |
| CTR de link | Cliques no link ÷ impressões × 100 |
| CPC de link | Gasto ÷ cliques no link |
| LPV por clique | LPV ÷ cliques no link × 100 |
| Perda clique-página | (1 − LPV ÷ cliques no link) × 100 |
| Página para checkout | InitiateCheckout ÷ LPV × 100 |
| Checkout para compra | Purchase ÷ InitiateCheckout × 100 |
| CVR clique para compra | Purchase ÷ cliques no link × 100 |
| CPM | Gasto ÷ impressões × 1.000 |
| Frequência por anúncio | Impressões ÷ alcance |

Quando um denominador for zero, nulo ou indisponível, a taxa é “não calculável”, nunca zero por conveniência.

## Agregação correta

- Somar gasto, impressões, cliques, LPVs e eventos aditivos por anúncio.
- Recalcular CTR, CPC, CPM e taxas do funil usando os totais agregados.
- Não somar alcance de anúncios para afirmar alcance único da campanha.
- Calcular frequência por anúncio. Se apresentar uma média de frequência, explique o método e a limitação; prefira não consolidar.
- Não misturar campos de tabelas incompatíveis na mesma consulta. Separe chamadas `get_data` por tabela, se necessário.
- Se o campo de status representar somente o estado atual, identifique-o como snapshot atual.
- Nunca usar campos de campanha como substitutos silenciosos de métricas de anúncio.
