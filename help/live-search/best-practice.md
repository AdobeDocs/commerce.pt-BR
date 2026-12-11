---
title: Práticas recomendadas do [!DNL Live Search]
description: Conheça as práticas recomendadas para implementar o [!DNL Live Search] na sua loja.
role: Admin, Developer
exl-id: f7700339-fb13-42fe-a249-17cd4ba36e1b
TQID: https://experienceleague.adobe.com/X9zgHooEzDJe-zzmLLXHdVVVFUHVX4be47dOUaJyUXU
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 41eabd906260d2e48fd86f830ae6ca87c6359e22
workflow-type: tm+mt
source-wordcount: '3023'
ht-degree: 0%
---
# Práticas recomendadas

Este artigo ajuda os merchandisers a aprimorar a funcionalidade de pesquisa do site, garantindo uma experiência perfeita e eficiente do comprador que maximize as taxas de conversão. Seguindo as estratégias descritas, você aprenderá a implementar recursos de pesquisa avançada e a refinar continuamente sua ferramenta de pesquisa para obter o desempenho ideal com o Adobe Commerce [!DNL Live Search].

Há vários fatores principais que determinam a relevância e a eficácia dos resultados da pesquisa:

- Dados de produtos bem estruturados garantem que os algoritmos de pesquisa possam corresponder de forma eficaz os produtos às consultas. Dados de produtos de baixa qualidade levam a resultados de pesquisa menos relevantes. Para afetar diretamente o sucesso de sua estratégia de merchandising:
  - Configure os atributos corretos como pesquisáveis com seu peso correspondente.
  - Verifique se os dados nesses atributos são relevantes.
- Uma experiência de pesquisa bem projetada cria confiança com os clientes e inspira confiança de que eles podem encontrar o que precisam.
- As regras de pesquisa são críticas, pois podem elevar a visibilidade de determinados produtos com base em popularidade, novos concorrentes, critérios promocionais ou qualquer outra estratégia de merchandising para atender aos requisitos da sua empresa.
- A navegação facetada permite que os compradores refinem sua pesquisa e obtenham resultados relevantes rapidamente.

Para entender como [!DNL Live Search] prioriza **correspondências exatas e próximas, correspondências de mesmo campo e correspondências entre campos**, e como esses fatores interagem com pesos e regras de pesquisa, consulte [Correspondência e classificação de pesquisa](search-relevance-matching.md).

Para gerenciar o [!DNL Live Search], vá para **Marketing** > *SEO e Pesquisa* > **[!DNL Live Search]** no Administrador do Adobe [!DNL Commerce]. 

## Otimizar a funcionalidade de pesquisa

Nesta seção, você aprenderá a otimizar sua funcionalidade de pesquisa usando recursos como preenchimento automático, sinônimos e aspectos.

### Preenchimento automático

O recurso de autocompletar, também conhecido como type-ahead ou autosuggestions, é um recurso de pesquisa interativa que exibe dinamicamente sugestões para os compradores à medida que eles inserem seus termos de pesquisa. Isso ajuda os compradores a encontrar produtos de maneira rápida e fácil, oferecendo sugestões em tempo real com base em suas informações.

O widget [!DNL Live Search] [[!DNL popover]](storefront-popover.md) habilita as opções de preenchimento automático de pesquisa para sugerir produtos populares. Com cada caractere digitado pelo comprador, o popover é atualizado com produtos sugeridos e imagens em miniatura dos principais resultados da pesquisa.

[!DNL Live Search] começa a retornar resultados quando o usuário digita dois caracteres. Para uma correspondência parcial, o número máximo de caracteres por palavra é 20. O número de caracteres em uma consulta &quot;pesquisar ao digitar&quot; não é configurável.

Saiba mais sobre o widget [popover](storefront-popover.md).

### Sinônimos e erros ortográficos

O Live Search gerencia erros ortográficos por padrão. Para incluir palavras que os compradores usam que diferem das palavras especificadas em seu catálogo, configure sinônimos. Você não quer perder uma venda porque alguém está procurando um &quot;sofá&quot;, enquanto seu produto está listado como um &quot;sofá&quot;. Você captura uma ampla variedade de termos de pesquisa inserindo todas as palavras possíveis que os clientes usam para localizar seus produtos. Para melhorar os resultados, [defina sinônimos como unidirecionais ou bidirecionais](synonyms-add.md#step-2-define-the-synonym-by-type).

#### Dicas para otimizar sinônimos

- Mapeie os nomes de marcas e abreviações para seus nomes completos, por exemplo &quot;HP&quot; para &quot;Hewlett-Packard&quot; e apelidos de produtos comuns, por exemplo &quot;iPhone&quot; para &quot;Apple iPhone&quot;.
- Inclua jargões específicos do setor e termos que os compradores usam alternadamente, por exemplo &quot;tênis&quot; e &quot;tênis de corrida&quot;.
- Atualize regularmente a lista de sinônimos com base em novas tendências de pesquisa, adições de produtos e comportamento do comprador.
- Teste a eficácia dos mapeamentos de sinônimos analisando os resultados da pesquisa e o feedback do comprador. Para melhorar a precisão e a relevância, refine os mapeamentos.

Saiba mais sobre sinônimos:

- [Tipos de sinônimos](synonyms-type.md)
- [Criar sinônimos](synonyms-add.md)
- [Gerenciar sinônimos](synonyms-manage.md)
- [Suporte de idioma](settings.md#language)

### Facetas

A funcionalidade de filtro e faceta é um componente crítico do site [!DNL Commerce], projetada para aprimorar a experiência do comprador permitindo que ele restrinja os resultados da pesquisa e localize produtos com mais eficiência. Essa funcionalidade ajuda os compradores a classificar grandes catálogos de itens aplicando critérios específicos, tornando o processo de compra mais rápido, fácil e satisfatório. Ao implementar filtros e facetas eficazes e fáceis de comprar, você pode ajudar os clientes a encontrar exatamente o que precisam de maneira rápida e eficiente, aumentando, em última análise, as taxas de satisfação e conversão.

Para configurar um atributo de produto como uma faceta, ele deve ter as seguintes [propriedades definidas](facets-add.md#step-1-add-a-facet):

- **[!UICONTROL Use in Search]** -  `Yes`
- **[!UICONTROL Use in Layered Navigation]** -  `Filterable (with results)`
- **[!UICONTROL Use in Search Results Layered Navigation]** -  `Yes`

#### Dicas para otimizar aspectos

- Determine os atributos mais relevantes para seus produtos e defina-os como [facetas dinâmicas](facets-type.md). 
- Defina e classifique atributos de produto que sejam consistentes em todo o catálogo e altamente relevantes para seus produtos, a fim de melhorar a relevância e os recursos de filtragem para seus compradores.
- Verifique se os rótulos de facetas são fáceis de entender e nomeados de forma consistente em todo o site. Por exemplo, use &quot;Intervalo de preços&quot; em vez de &quot;Custo&quot;.
- Evite sobrecarregar os compradores, limitando o número de facetas às mais importantes. Muitas opções podem causar fadiga de decisão. Por padrão, [!DNL Live Search] está limitado a no máximo 100 atributos configurados como facetas e 30 compartimentos retornados em cada faceta. Os comerciantes qualificados podem solicitar um aumento máximo de 500 facetas por meio do [Suporte da Adobe](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"}; a aprovação está sujeita à qualificação e avaliação de desempenho. Saiba mais sobre [limitações de facetas](boundaries-limits.md#facets).
- Permite que os compradores selecionem vários critérios de filtro simultaneamente para refinar os resultados. Por exemplo, permitir que os compradores selecionem as cores &quot;Vermelho&quot; e &quot;Azul&quot;.
- Exiba o número de produtos disponíveis ao lado de cada opção de faceta para dar aos compradores uma ideia dos resultados de pesquisa que eles podem esperar.
- Para manter a interface limpa e gerenciável, especialmente em dispositivos móveis, implemente seções de facetas recolhíveis.
- Permita que os compradores redefinam facilmente facetas individuais ou todos os filtros selecionados para iniciar uma nova pesquisa.

Saiba mais sobre aspectos:

- [Tipos de facetas](facets-type.md)
- [Adicionar facetas](facets-add.md)
- [Gerenciar facetas](facets-manage.md) (editar, fixar uma faceta, excluir, publicar)
- [Faceting de preço](settings.md#price-faceting)

## Melhorar relevância dos resultados da pesquisa

Esta seção discute como melhorar a relevância dos resultados da pesquisa implementando regras de pesquisa eficazes e usando metadados de produto para garantir que atributos precisos e detalhados sejam pesquisáveis.

### Imagens

Certifique-se de que os produtos secundários dos produtos configuráveis tenham imagens com as funções corretas. Produtos principais ou secundários ausentes fazem com que o resultado da pesquisa não tenha imagens.

>[!NOTE]
>
>As imagens nos resultados de pesquisa diferem dependendo do termo de pesquisa. Se o termo de pesquisa determinar que um produto secundário é mais relevante, as imagens do produto secundário substituirão as imagens do produto principal.

### Pesquisar regras

Para otimizar sua taxa de conversão e receita, você deve implementar regras de pesquisa eficazes. Ajuste classificações de produtos com base em dados de vendas, níveis de estoque e promoções com o [Pesquisar merchandising](rules.md).

É crucial estabelecer uma regra de pesquisa padrão bem planejada. Sua [regra padrão](rules.md#default-rule) determina como os resultados da pesquisa são classificados e exibidos inicialmente para os compradores, melhorando sua experiência geral e aumentando a probabilidade de compra. O monitoramento e o ajuste regulares dessa regra garantem que ela continue a atender às necessidades e aos objetivos de negócios do comprador de maneira eficaz.

#### Dicas para otimizar as regras de pesquisa

- Fixar ou impulsionar produtos com altos volumes de vendas ou atividade de vendas recente.
- Priorize produtos com altas classificações e análises positivas.
- Verifique se os itens em estoque estão classificados acima.
- Priorize levemente os produtos com margens de lucro mais altas sem comprometer a relevância.
- Destaque os produtos que estão à venda ou que fazem parte de promoções especiais.
- Defina regras de pesquisa durante os períodos de promoção ou de vendas automaticamente usando o intervalo de datas durante o período de promoção.
- Sempre use o painel &quot;Testar a regra&quot; para visualizar como sua estratégia de classificação inteligente afeta os resultados reais da pesquisa para consultas diferentes.
- Ao habilitar a classificação inteligente, ajuste o **[Aumento de classificação inteligente](rules-add.md#intelligent-ranking-boost)** no editor de regras para equilibrar sinais de estilo de popularidade com relevância textual e verificar resultados para consultas de destino em **Testar sua regra**. O aumento de classificação inteligente não está disponível para a estratégia **Nenhuma**.
- Personalize os resultados da pesquisa com base no comportamento individual do comprador usando [classificação inteligente](rules-add.md#intelligent-ranking), como &quot;recomendado para você&quot;, &quot;mais visto&quot; e assim por diante. Para adaptar o comportamento do comprador, você deve garantir que o evento seja implementado corretamente. Para comerciantes da Luma, o evento está disponível por padrão. Para implementações headless ou personalizadas, você deve [implementar um evento](https://developer.adobe.com/commerce/services/shared-services/storefront-events/) com base nas suas necessidades específicas.

Saiba mais sobre regras de pesquisa:

- [Espaço de trabalho de merchandising](rules-workspace.md#set-the-scope)
- [Requisitos](rules.md#requirements)
- [Regra de pesquisa padrão](rules.md#default-rule)
- Gerenciar regras de pesquisa
  - [Criar](rules-add.md)
  - [Editar, exibir, excluir](rules-manage.md)
- Coleção de dados
  - [[!DNL Live Search] eventos](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search)
  - [Coletor de eventos do Adobe Commerce](https://developer.adobe.com/commerce/services/shared-services/storefront-events/reference/event-framework)
  - [Eventos do GitHub Commerce](https://github.com/adobe/commerce-events/tree/main/examples) 

### Aproveitar metadados do produto

Verifique se atributos de produto precisos e detalhados estão [configurados como pesquisáveis](workspace.md#set-attributes-as-searchable). Observe que os atributos SKU, nome e categoria podem ser pesquisados por padrão e não podem ser excluídos da pesquisa. Para obter melhores resultados, não use espaços nas SKUs.

Escolher quais atributos tornar pesquisáveis tem um grande impacto na qualidade da pesquisa. Tornar muitos atributos pesquisáveis pode reduzir a relevância e causar correspondências inesperadas, mesmo que aumente o número de resultados retornados. Esta seção explica como selecionar atributos pesquisáveis deliberadamente para equilibrar a cobertura e a relevância.

**Atributos pesquisáveis recomendados:**

- **Nome do produto** - Alta intenção, descreve diretamente o produto.
- **Descrição principal** - Detalhes concisos do produto que os compradores esperam corresponder.
- **Marca** - os compradores frequentemente pesquisam por marca.
- **Número/estilo do modelo** - Identificadores específicos com intenção clara.
- **Principais recursos** - Características importantes de distinção (por exemplo, &quot;impermeável&quot;, &quot;sem fio&quot;).
- **Material/Tecido** - Para categorias de moda e móveis.

**Evite tornar esses atributos pesquisáveis:**

- **Descrições ou especificações longas** - texto em excesso cria ruído e correspondências inesperadas.
- **Caminhos de categorias** - Pode causar resultados irrelevantes devido a termos de taxonomia amplos.
- **Códigos SKU internos com caracteres mistos** - Cria falsos positivos em correspondências parciais.
- **Campos administrativos** - Notas internas ou códigos de depósito não relevantes para compradores.
- **Marcas de formatação ou conteúdo do HTML** - O conteúdo técnico não melhora a relevância.

#### Problemas comuns causados por atributos pesquisáveis incorretos

Tornar pesquisáveis os atributos errados pode frustrar os compradores e criar escalonamentos de suporte.

| Exemplo | Cenário | Recomendação |
|---------|----------|----------------|
| **Efeitos colaterais de contenção e preenchimento automático** | Um comerciante torna pesquisáveis longas descrições de produtos. Um comprador pesquisa por &quot;pode&quot; (procurando contêineres). Devido à origem e à correspondência parcial, aparecem produtos com &quot;pode&quot; como parte de palavras maiores em suas descrições, como &quot;americano&quot;, &quot;cobertura&quot; ou &quot;tela&quot;. Produtos não relacionados à superfície de intenção do comprador, e eles perdem a confiança na pesquisa. | Reduza campos pesquisáveis a atributos de alta intenção, como nome do produto e descrição principal. Valide os termos de pesquisa principais para identificar correspondências problemáticas. Use as regras de merchandising de pesquisa ou redirecionamentos para lidar com casos de borda conhecidos específicos. |
| **A classificação por popularidade aumenta a correspondência ruidosa** | Um comerciante define a classificação como &quot;Mais comprados&quot; e inclui caminhos de categoria e descrições longas como atributos pesquisáveis. Um comprador procura por uma &quot;bolsa de laptop&quot;. A ampla correspondência retorna bolsas de notebook, acessórios para notebook, bolsas para outros propósitos e os próprios notebooks. Como os notebooks são comprados com mais frequência do que as bolsas de laptop, eles estão no topo da lista. O comprador percebe a classificação como incorreta, mesmo que o sistema esteja funcionando como configurado. | Remova atributos pesquisáveis e ruidosos, como caminhos de categoria. Quando o conjunto de correspondências for mais preciso, aplique as estratégias de classificação baseadas em popularidade. Monitore a análise de pesquisa para identificar consultas em que esse padrão ocorre. |
| **O caminho da categoria cria falsos positivos** | Um comerciante torna o caminho completo da categoria pesquisável (por exemplo, &quot;Casa > Cozinha > Equipamentos > Pequenos Equipamentos&quot;). Um comprador procura por &quot;escritório doméstico&quot;. Os produtos da categoria &quot;Página inicial&quot; correspondem mesmo se forem itens de cozinha, pois a categoria &quot;Página inicial&quot; existe no caminho da categoria. Aparelhos de cozinha, decoração de casa e outros produtos não relacionados aparecem nos resultados, diluindo relevância. | Não torne os caminhos de categoria pesquisáveis; use facetas para permitir que os compradores filtrem por categoria. Se a filtragem de categoria for essencial para sua estratégia de pesquisa, implemente-a por meio de regras de merchandising em vez de atributos pesquisáveis. |

#### Pesar os atributos pesquisáveis adequadamente

Para aumentar a relevância da pesquisa, atribua um peso a cada atributo pesquisável. Os atributos com um peso maior aparecem mais alto nos resultados da pesquisa. Vários critérios, como peso da pesquisa, afetam a classificação de relevância. Isso significa que, às vezes, os atributos com menor peso de pesquisa ainda podem ter mais relevância do que os atributos com maior peso de pesquisa. Outros critérios podem incluir o número de correspondências em qualquer atributo, a posição do termo de pesquisa encontrado e a estrutura geral do texto antes e depois de um termo de pesquisa.

**Prioridades de peso:**

- **Maior peso (9-10):** Nome do produto, marca
- **Peso do Medium (6-8):** Número do modelo, descrição principal, recursos principais
- **Peso mais baixo (3-5):** Descrições secundárias, materiais, especificações

Verifique se cada produto tem conteúdo relevante em cada atributo pesquisável. Não é recomendável definir um atributo como pesquisável se ele tiver grandes quantidades de conteúdo, o que pode reduzir a relevância dos resultados da pesquisa.

#### Solução de problemas

Se os resultados da pesquisa forem aleatórios ou irrelevantes, use esta lista de verificação antes de classificá-la como um defeito do produto. Para cenários de classificação específicos, como uma classificação de produto principal abaixo de seus acessórios, consulte [Solução de problemas [!DNL Live Search]](playbook.md#relevance).

1. **Revisar configuração de atributo pesquisável:**

   - Lista todos os atributos atualmente definidos como pesquisáveis.
   - Identifique atributos amplos ou ruidosos (descrições longas, caminhos de categoria, campos administrativos).
   - Remova o status pesquisável dos atributos que não representam a intenção do comprador.

1. **Validar correspondências de consulta em relação aos atributos principais:**

   - Teste as consultas de pesquisa mais comuns.
   - Verifique se os resultados correspondem principalmente ao nome e à marca do produto, em vez de texto tangencial.
   - Verifique se os resultados inesperados compartilham apenas correspondências fracas no conteúdo de forma longa.

1. **Testar com e sem campos ruidosos:**

   - Remova temporariamente o status pesquisável dos campos de caminho de categoria e descrição longa.
   - Execute novamente consultas problemáticas para ver se a relevância melhora.
   - Se os resultados melhorarem, ajuste a configuração permanentemente.

1. **Usar regras de merchandising para exceções:**

   - Para consultas conhecidas específicas que precisam de tratamento especial, crie regras de pesquisa direcionadas.
   - Não tente resolver casos de borda tornando mais atributos pesquisáveis.
   - Use redirecionamentos para pesquisas de nomes de marca ou erros ortográficos comuns.

1. **Monitorar e iterar:**

   - Use o [Espaço de trabalho de desempenho](performance.md) para rastrear taxa de resultados zero e taxas de click-through.
   - Revise as principais consultas de pesquisa semanalmente para identificar novos padrões.
   - Ajuste atributos e pesos pesquisáveis com base em dados, não em suposições.

Saiba mais sobre atributos de produto para pesquisa:

- [Definir atributos como pesquisáveis](workspace.md#set-attributes-as-searchable)
- [Atribuir peso aos atributos](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/catalog/search/search-results#weighted-search)

## Monitorar resultados da pesquisa

Para otimizar os resultados da pesquisa com [!DNL Live Search], monitore KPIs para entender como os compradores interagem com a funcionalidade de pesquisa. Esses dados o orientam a atualizar e refinar regularmente as regras de pesquisa.

Você pode monitorar esses KPIs no [!DNL Live Search] [Espaço de trabalho de desempenho](performance.md), onde encontra as seguintes métricas: 

- **Pesquisas Exclusivas** - A contagem de consultas de pesquisa distintas executadas no site [!DNL Commerce]. O sistema conta cada pesquisa única apenas uma vez, mesmo que os mesmos compradores ou compradores diferentes a repitam várias vezes. Essa métrica ajuda você a entender a diversidade de termos de pesquisa usados por clientes e fornece insights sobre quais produtos ou informações os compradores estão procurando. O rastreamento de pesquisas exclusivas permite:

  - Identifique tendências de pesquisa populares e itens pesquisados com frequência.
  - Detecte possíveis lacunas no catálogo ou conteúdo do produto.
  - Otimize sua funcionalidade de pesquisa adicionando [sinônimos](synonyms.md), criando ou atualizando regras de pesquisa.

- **Posição média de clique** - Indica a posição média dos resultados de pesquisa clicados pelos compradores após executar uma consulta de pesquisa no site. Essa métrica fornece insights sobre a relevância e a eficácia dos resultados da pesquisa.

  Uma posição de clique média mais baixa (mais próxima a 1) sugere que os compradores encontrem resultados relevantes rapidamente, indicando que sua estratégia de pesquisa é eficaz. Ele ajuda você a entender o comportamento do comprador e a distância que ele está disposto a percorrer para encontrar o produto desejado. Se a posição média dos cliques for alta, isso poderá indicar que os resultados mais relevantes não estão aparecendo na parte superior, o que exige uma revisão e otimização da estratégia de pesquisa.

- **Taxa de Click-Through (CTR)** - Mede a porcentagem de compradores que clicam em um resultado de pesquisa após executar uma consulta de pesquisa. Um CTR alto indica que os resultados da pesquisa são relevantes e atraentes para os compradores, pois eles estão clicando nos resultados encontrados. O monitoramento da CTR pode ajudar a identificar áreas que precisam ser melhoradas. A baixa CTR sugere que os resultados da pesquisa não correspondem à intenção do comprador, solicitando a necessidade de refinar as regras de pesquisa, aprimorar os dados do produto ou melhorar a apresentação dos resultados.

- **Índice de conversão** - Indica a eficácia do recurso de pesquisa na promoção de vendas e na realização de metas comerciais. Ele reflete a eficácia geral da funcionalidade de pesquisa para atender às necessidades do comprador e facilitar uma experiência de compra tranquila. Uma alta taxa de conversão indica que os resultados da pesquisa são altamente relevantes e persuasivos, levando os compradores a concluir as compras. Se a taxa de conversão for baixa, isso sugere problemas com relevância de pesquisa, disponibilidade de produto ou a jornada geral do comprador, desde a pesquisa até a compra.

- **Nenhum resultado** - Mede a porcentagem de consultas de pesquisa no site [!DNL Commerce] que não retorna resultados. Essa métrica é essencial para entender com que frequência as pesquisas dos compradores não são bem-sucedidas e pode fornecer insights sobre possíveis lacunas no catálogo de produtos ou na configuração de pesquisa. Uma alta taxa de resultados zero pode frustrar os compradores, resultando em uma experiência de compra ruim e em potencial perda de clientes. Ele pode indicar produtos ou categorias ausentes no catálogo que os compradores estão procurando, orientando as decisões de inventário e de listagem de produtos.

  Para reduzir a taxa de resultados zero, é possível:

  - Ofereça termos de pesquisa alternativos ou relacionados, como [sinônimos](synonyms.md), quando nenhuma correspondência exata for encontrada.
  - Revise regularmente consultas com zero resultados para identificar padrões e fazer os ajustes necessários no catálogo de produtos e nas configurações de pesquisa.

- **Resultados Populares** - Aperfeiçoe os resultados da pesquisa alinhando-os às preferências e aos comportamentos do comprador.

Você pode usar esses dados de métrica para otimizar a funcionalidade de pesquisa das seguintes maneiras:

- Para classificar produtos populares em posições mais altas nos resultados de pesquisa, implemente regras. Os produtos frequentemente clicados ou comprados podem ter prioridade para aparecer no topo. Prepare manualmente listas de produtos populares para consultas de pesquisa específicas e verifique se esses itens são exibidos de forma destacada.
- Destaque os produtos que estão em tendência ou que tiveram um pico de popularidade recentemente. Essa estratégia é eficaz durante eventos sazonais, feriados ou períodos promocionais. Para isso, use a classificação inteligente que melhor se adapta ao seu caso de uso e necessidade de negócios ao configurar uma regra de pesquisa.
- Destaque os filtros ou aspectos populares; se os compradores filtrarem com frequência por determinadas marcas ou intervalos de preço, torne essas opções mais proeminentes fixando esses aspectos e classificando-os de acordo.
- Quando uma pesquisa produzir zero resultado, use os dados de resultados populares para sugerir produtos alternativos ou categorias relacionadas que tenham alto engajamento do comprador.
- Para identificar palavras-chave importantes, analise termos de pesquisa populares e dados do produto. Para melhorar a relevância da pesquisa, otimize os atributos pesquisáveis do produto com essas palavras-chave.
- Analise regularmente os dados de seus resultados para entender as tendências em constante mudança, as preferências e o comportamento do comprador, identificar os principais termos de pesquisa e detectar problemas. Use esse loop de comentários para refinar e melhorar continuamente suas regras de pesquisa e ofertas de produtos.

Para obter os dados corretos no relatório [!DNL Live Search], você deve garantir que o evento seja implementado corretamente. Para comerciantes da Luma, o evento está disponível por padrão. Para implementações headless ou personalizadas, você deve [implementar um evento](https://developer.adobe.com/commerce/services/shared-services/storefront-events/) com base nas suas necessidades específicas.
