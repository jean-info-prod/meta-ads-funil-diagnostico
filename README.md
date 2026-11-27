# meta-ads-funil-diagnostico

Skill para Claude que investiga por que campanhas de Facebook/Instagram Ads gastam sem gerar vendas. O diagnóstico percorre o funil em ordem, para na primeira etapa comprovadamente problemática e entrega um único gargalo principal, evidência, hipótese, ação de validação e limitações.

## O que faz

- Consulta dados do Meta Ads pelo Windsor.ai MCP, conector `facebook`, em granularidade de anúncio.
- Confirma conectores e campos antes de consultar métricas.
- Compara vendas registradas na Kiwify com eventos de compra registrados pela Meta.
- Analisa entrega, criativo, clique, página, checkout e oferta/público, nessa ordem.
- Calcula o CPA máximo com base no ticket de US$ 6,90 e nas taxas reais informadas.
- Mostra a taxa de conversão necessária para que o CPC observado caiba no CPA máximo.
- Produz relatório em português do Brasil.

## O que não faz

- Não cria nem edita criativos.
- Não audita políticas de anúncios.
- Não altera campanhas, anúncios, públicos, orçamento ou configurações.
- Não chama `execute_action` nem qualquer ação de escrita do Windsor.ai.
- Não inventa taxas, campos, câmbio, benchmarks ou métricas.

## Estrutura

```text
meta-ads-funil-diagnostico/
├── SKILL.md
├── references/
│   ├── arvore-diagnostico.md
│   ├── campos-windsor.md
│   └── minimos-e-limites.md
├── templates/
│   └── relatorio.md
└── README.md
```

## Pré-requisitos

1. Uma conta Windsor.ai com a fonte Meta Ads/Facebook conectada.
2. O conector Windsor.ai disponível e autorizado no Claude.
3. A conta de anúncios correta conectada ao Windsor.ai.
4. Os dados fornecidos pelo usuário: período, quantidade de vendas Kiwify, taxas por venda e moeda/câmbio da conta.

A skill não conecta o Windsor.ai por conta própria. No Claude, adicione o conector Windsor.ai pelo diretório de conectores e autorize a conta. A documentação do Windsor.ai está em <https://mcp.windsor.ai/docs>.

## Como usar

Depois de instalar e ativar a skill, peça, por exemplo:

> Analise minha campanha da Meta que está gastando e não vende. Faça o diagnóstico completo do funil.

A skill deve perguntar, antes de consultar os dados:
- período inicial e final;
- quantas vendas a Kiwify registrou nesse período;
- total de taxas por venda (Kiwify + meios de pagamento), em USD ou com moeda/conversão informada;
- moeda da conta de anúncios e câmbio por USD, se não for dólar.

Depois, ela consulta `get_connectors`, `get_options`, `get_fields` e `get_data`, sem executar ações de escrita.

## Instalação

### Claude.ai

1. Baixe o ZIP desta skill.
2. Abra Claude → **Customize / Personalizar → Skills**.
3. Escolha a opção para adicionar/enviar uma skill e faça upload do ZIP.
4. Ative a skill na lista.
5. Confirme que o conector Windsor.ai também está adicionado e autorizado.

A disponibilidade de Skills personalizadas depende do plano e de a execução de código estar habilitada. A interface pode variar conforme a versão do Claude.

### Claude Code

Clone o repositório diretamente na pasta pessoal de skills:

```bash
git clone https://github.com/SEU-USUARIO/meta-ads-funil-diagnostico.git ~/.claude/skills/meta-ads-funil-diagnostico
```

Ou copie a pasta do repositório para `.claude/skills/meta-ads-funil-diagnostico/` dentro de um projeto. O Claude Code descobre skills instaladas nesses diretórios.

## Publicar no GitHub

1. Crie um repositório chamado `meta-ads-funil-diagnostico`.
2. Envie a pasta e todos os arquivos mantendo a estrutura indicada.
3. Faça o commit e publique no GitHub.
4. Para Claude.ai, envie o ZIP da pasta da skill; para Claude Code, clone o repositório no diretório de skills.
5. Antes de usar, conecte o Windsor.ai e confira se a fonte `facebook` está autorizada.

## Personalização dos limites

Edite `references/minimos-e-limites.md` para ajustar os mínimos de gasto, impressões, cliques, LPVs e checkouts. Os benchmarks opcionais começam como `null` para evitar comparações arbitrárias. Use o histórico da própria conta sempre que possível.

## Segurança

A skill é somente leitura. O conjunto permitido de ferramentas Windsor é `get_connectors`, `get_options`, `get_fields` e `get_data`. Nunca habilite nem execute ações de escrita no contexto deste diagnóstico.
