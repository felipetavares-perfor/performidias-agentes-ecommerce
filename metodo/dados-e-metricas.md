# Dados, métricas e reconciliação

## Dados mínimos
| Pergunta | Dados necessários |
|---|---|
| Ranking de produtos | SKU/modelo, quantidade, período; receita/categoria se disponíveis |
| Mix e participação | Mesmo universo e definição de receita/unidades em numerador e denominador |
| Estoque | SKU/variação, saldo disponível, local e atualização; histórico para rupturas |
| Conversão de produto | Eventos/dimensões compatíveis; IDs de produto e definição de taxa |
| Margem | Custos e despesas explicitados; receita na mesma definição |
| Canais e mídia | Conta, campanha, período, gasto, evento/receita atribuída, janela e modelo |

Não use dados pessoais de consumidores no ranking agregado. O ID de pedido pode ser pseudonimizado se necessário para deduplicação ou cesta.

## Fórmulas
| Indicador | Fórmula e limite |
|---|---|
| Ticket médio | Receita ÷ pedidos únicos, na mesma fonte e janela; unidades não são pedidos |
| CPA | Investimento ÷ conversões correspondentes, com evento e escopo declarados |
| CAC | Custo de aquisição definido ÷ novos clientes deduplicados; CPA não substitui CAC |
| ROAS | Receita atribuída validada ÷ investimento correspondente; não é lucro |
| CTR | Tipo de clique definido ÷ impressões; indicar clique no link ou todos |
| CPC | Investimento ÷ cliques do tipo declarado |
| CPM | Investimento ÷ impressões × 1.000 |
| Conversão do site | Declarar fórmula: sessões com compra ÷ sessões difere de eventos de compra ÷ sessões |
| Receita por sessão | Receita e sessões compatíveis da mesma fonte/janela |
| Share | Valor do recorte ÷ total do universo informado |
| Variação absoluta | Atual − anterior |
| Variação percentual | (Atual ÷ anterior − 1) × 100, somente com base anterior válida e não nula |
| Cobertura de estoque | Saldo disponível ÷ unidades médias por dia do período declarado |

Recalcule a razão dos totais; nunca faça média simples de CPA/ROAS/CPC/CTR entre linhas. Denominador zero ou indisponível gera “não calculável”, com motivo; não infinito ou falso zero.

Alcance único não é somável entre dias/campanhas sem deduplicação. Frequência usa recorte nativo ou impressões ÷ alcance deduplicado; não média simples. Siglas ambíguas devem ter denominador escrito.

## Granularidade e reconciliação
- Receita por item pode excluir componentes do pedido; diferença com total do pedido não prova erro.
- Identificadores de SKU/modelo variam entre sistemas. Valide joins e cardinalidade antes de cruzar.
- Use IDs de entidades de mídia; na ausência, chaves compostas e nomes exatos. Agregação por nomenclatura requer verificação.
- Registre linhas lidas/excluídas, não mapeados e divergências com a fonte oficial.
- Séries sem datas não comprovam pausa. Eventos de funil podem não pertencer à mesma coorte.
- Não preencha consultas vazias por valores históricos. Sem cobertura compatível, limite a conclusão.
