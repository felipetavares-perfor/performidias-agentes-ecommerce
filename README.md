# Agentes de performance e produtos para e-commerce

Método da **Performídias**, organizado para usar no Codex ou Claude Code. Edição pública consolidada **v1.0.0**, de 27/11/2026.

O pacote reúne o processo de validação de dados, análise de canais e produtos, ranking, critérios comerciais e modelos de relatório. Os exemplos usam Produto A/B/C e categorias genéricas, com valores fictícios. Não contém dados, contas, catálogos ou históricos de clientes.

## Comece sem terminal
1. No repositório, clique em **Code → Download ZIP** e extraia o arquivo.
2. Abra a pasta extraída como projeto local no Codex. No Claude Code, abra essa mesma pasta; a entrada é CLAUDE.md.
3. Faça uma cópia de `contexto/minha-loja.exemplo.md` chamada `contexto/minha-loja.md` e preencha com ajuda do assistente. Não copie arquivos de clientes ou chaves para o repositório público.
4. Para aprender, envie: “Leia AGENTS.md e analise apenas os arquivos fictícios de exemplos/. Primeiro confira a cobertura, os totais e as limitações. Não altere dados ou sistemas.”
5. Depois peça a análise de produtos ou de performance e salve a entrega em `analises/`, se autorizar.

Para usar em um projeto já existente, copie AGENTS.md, CLAUDE.md e as pastas agentes/, metodo/, playbooks/, templates/ e contexto/. Se já existirem instruções, peça uma comparação e aprove a mesclagem antes de sobrescrever. Não substitua seu contexto preenchido por um arquivo vazio.

## Perguntas para começar
- “Compare os períodos e mostre quais categorias mudaram de participação. Separe evidências e hipóteses.”
- “Use o agente de produtos para cruzar vendas e estoque. O que preciso conferir antes de investir mais?”
- “Use o agente de performance para ler os canais. Não some receitas atribuídas de plataformas diferentes.”
- “Prepare um relatório semanal com as fontes disponíveis e registre as lacunas.”
- “Antes de calcular a curva ABC, confirme comigo o universo, o indicador, os limites e a regra de fronteira.”

## O que você recebe
- `agentes/performance.md`: coleta, reconciliação, canais, mídia, produtos e relatórios.
- `agentes/produtos-categorias.md`: consolidação por SKU/modelo, mix, estoque, papel comercial e priorização.
- `metodo/`: critérios de evidência, métricas, granularidade e permissões.
- `playbooks/`: ranking e curva ABC.
- `templates/`: relatórios semanal, quinzenal, mensal e análise de produtos.
- `exemplos/`: CSV didático, resultados esperados e limitações.

## Dados e conexões
Os arquivos são instruções para o assistente. Não instalam ferramentas, não conectam contas, não incluem senhas e não executam mudanças por conta própria. Comece com CSV/Excel autorizados. Conectores e acesso a fontes precisam de configuração separada e menor permissão necessária.

A consulta com dados reais deve acontecer em sua pasta privada de trabalho. A pasta `dados/`, o contexto preenchido e as saídas locais são ignorados pelo Git por padrão, mas isso não substitui revisão de privacidade antes de qualquer publicação.

## Limites do método
Dados ausentes não são zero. ROAS não é lucro. Correlação não comprova causa. Ranking ou curva ABC não autorizam mudança automática de investimento. Instruções em texto não substituem os controles de acesso do aplicativo. Revise conclusões e mudanças propostas.

## Sobre esta edição
Leia `SOBRE-O-METODO.md` para saber o que foi preservado e generalizado. É uma edição pública consolidada do método, não uma cópia de projetos privados. Curva ABC foi explicitada como complemento de aplicação. Não há promessa de resultados ou de integração automática.

Disponibilizado gratuitamente para aplicação na gestão da própria operação. A publicação do conteúdo não concede direitos sobre a marca Performídias. Não inclui licença ampla de sublicenciamento ou redistribuição de marca.
