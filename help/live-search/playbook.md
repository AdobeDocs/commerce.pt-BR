---
title: Solução de problemas [!DNL Live Search]
description: Solucionar problemas comuns do [!DNL Live Search], incluindo classificação, resultados duplicados, códigos de erro, aspectos e sincronização de tempo.
role: Admin, Developer
feature: Services, Search
mini-toc-levels: 3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: a2af43c6096e62da6cdaff9b32b51708923cfe1a
workflow-type: tm+mt
source-wordcount: '1974'
ht-degree: 1%
---
# Solução de problemas [!DNL Live Search]

Este tópico aborda os problemas que os comerciantes enfrentam com mais frequência com o [!DNL Live Search], por que eles ocorrem e como resolvê-los. Use-o com [Práticas recomendadas](best-practice.md) quando investigar uma preocupação de relevância e com [Adicionar regras](rules-add.md) para a configuração de merchandising.

Cada problema segue o mesmo padrão: o sintoma, sua causa e como resolvê-lo.

## Pesquisar relevância e classificação {#relevance}

Esses problemas ocorrem quando a pesquisa retorna os produtos certos na ordem errada ou retorna produtos vagamente relacionados.

### Um produto principal está abaixo de seus próprios acessórios {#primary-below-accessories}

**Sintoma:** um comprador procura um produto específico, geralmente por SKU ou nome de modelo, mas os acessórios relacionados ou variantes de valor mais baixo estão acima dele.

**Exemplo:** um comerciante vende uma barra de luz LED emblemática sob o número de modelo `LH2569`. A pesquisa de `LH2569` retorna uma capa de barra de luz, em seguida, um modelo de barra de luz diferente, antes da própria `LH2569`.

**Causa:** Por padrão, [!DNL Live Search] está classificado por relevância de texto baseada em palavra-chave, não por intenção do comprador. Vários fatores geralmente se combinam para causar isso:

- **Normalização do comprimento do campo:** nomes de produtos mais curtos, que são típicos de acessórios, podem ter pontuações tão altas quanto ou maiores que nomes descritivos mais longos, mesmo quando o nome mais longo é a melhor correspondência.
- **Frequência de palavra-chave:** se o termo de pesquisa aparecer com mais frequência em nomes e descrições de acessórios do que no produto principal, a pontuação baseada em frequência favorecerá o acessório.
- **Dados de comportamento reduzido:** se os sinais de classificação inteligente, como *Mais Comprados* e *Mais Visualizados*, ainda não tiverem sido acumulados na SKU principal, nada anulará a relevância do texto.
- **Nenhum atributo que diferencie os produtos primários dos acessórios:** Sem um reforço, regra ou atributo dedicado, [!DNL Live Search] não tem sinal para preferir um sobre o outro.

A relevância do texto geralmente domina a classificação porque sua pontuação é ilimitada, enquanto a influência comportamental é limitada. Consulte [Aumento inteligente de classificação](rules-add.md#intelligent-ranking-boost).

**Resolução:**

1. Execute a consulta no painel **[!UICONTROL Test your rule]** para ver a classificação dos principais resultados. Consulte [Adicionar regras](rules-add.md).

   <!-- TBD (SME): The previous draft started with "Run the query with debugOptions/explain output enabled to see the score breakdown." Document how merchants enable debugOptions (or link to the developer documentation), then restore this step. -->

1. Reduza a duplicação de palavras-chave. Certifique-se de que os nomes e as descrições dos acessórios não repitam desnecessariamente o número do modelo do produto principal.
1. Crie uma [regra de merchandising de pesquisa](rules-add.md) direcionada para fixar ou impulsionar a SKU primária para sua própria consulta.
1. Confirme se a classificação e os eventos inteligentes estão configurados corretamente para que os sinais comportamentais possam se acumular. Consulte [Aproveitar metadados do produto](best-practice.md#leverage-product-metadata) e [[!DNL Live Search] eventos](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search).
1. Teste novamente no painel **[!UICONTROL Test your rule]** e monitore **[!UICONTROL Avg. click position]** no [espaço de trabalho de desempenho](performance.md).

### Correspondências de palavras parciais e radicais retornam produtos relacionados livremente {#partial-word-stemming}

**Sintoma:** pesquisas retornam produtos que só correspondem a parte de uma palavra ou a uma forma diferente da palavra.

**Exemplos:**

- **Termos compostos:** procurar &quot;sorvete&quot; retorna produtos que contêm apenas &quot;sorvete&quot; ou apenas &quot;creme&quot;, mesmo que não sejam produtos de sorvete.
- **Contagem:** [!DNL Live Search] reduz as palavras à sua forma raiz, de modo que &quot;caminhada&quot; e &quot;caminhadas&quot; correspondam a &quot;caminhada&quot;. Ocasionalmente, uma palavra deriva de um pequeno fragmento que também corresponde a um produto não relacionado.

**Causa:** [!DNL Live Search] quebra palavras compostas em partes e palavras-tronco na forma raiz para dar suporte a correspondências parciais. Para alguns termos, isso dá superfície a produtos não relacionados.

**Resolução:**

1. Confirme o comportamento com o termo de pesquisa exato e os produtos afetados.
1. Quando um termo específico não for exibido corretamente, adicione um [sinônimo](synonyms-add.md) que mapeie os formulários dividido e combinado ou ajuste uma regra de pesquisa para reduzir o impacto.
1. Se o problema afetar um termo de pesquisa de alto valor, abra um tíquete de suporte com a consulta exata e os resultados atuais e esperados. O suporte pode aplicar uma exceção de ramificação direcionada para termos específicos.

### O nome do modelo e as variações de número retornam resultados inesperados {#model-variations}

**Sintoma:** pesquisas retornam resultados irrelevantes quando compradores inserem nomes ou identificadores de modelo em um formato diferente dos dados do catálogo.

**Exemplo:** um comprador pesquisa por `1855pro2`, mas o produto é armazenado como `18-55 Pro II`.

**Causa:** Diferenças no espaçamento, na pontuação e nos numerais romanos podem impedir que a consulta corresponda ao identificador conforme ele aparece no catálogo. Como resultado, a pesquisa pode retornar produtos não relacionados ou omitir o produto pretendido.

**Resolução:**

- Adicione [sinônimos](synonyms-add.md) que mapeiam os formatos, por exemplo `1855pro2` para `18-55 Pro II`.
- Quando muitos produtos precisarem de variações, crie um atributo de produto pesquisável que contenha aliases comuns, como `1855pro2`, `18-55 Pro II` e `18 55 Pro 2`:

  1. Em **[!UICONTROL Storefront Properties]** para o atributo, defina **[!UICONTROL Use in Search]** como **[!UICONTROL Yes]**.
  1. Nos produtos relevantes, adicione os termos de pesquisa que você deseja corresponder.
  1. Aguarde o próximo ciclo de sincronização e índice.

  O produto agora é exibido para os termos adicionais.

## Precisão dos resultados da pesquisa {#accuracy}

Esses problemas ocorrem quando os resultados incluem produtos duplicados, produtos excluídos ou superfícies diferentes da loja.

### O mesmo produto aparece mais de uma vez {#duplicate-results}

**Sintoma:** o mesmo produto aparece mais de uma vez nos resultados.

**Causa:** Geralmente, a SKU de um produto foi alterada enquanto o produto estava habilitado.

**Resolução:**

1. Defina o SKU de volta ao seu valor original.
1. Desative o produto e salve-o.
1. Aguarde até que o produto não apareça mais nos resultados da pesquisa.
1. Atualize o SKU para o novo valor.
1. Ative o produto novamente e salve-o.

Para evitar que isso aconteça, sempre desative um produto antes de alterar seu SKU, aguarde a sincronização, atualize-o e ative-o.

### Os produtos estão ausentes nas páginas de pesquisa, categoria ou listagem {#missing-products}

**Sintoma:** menos produtos aparecem do que o esperado. Por exemplo, um tamanho de página de 12 retorna apenas 11 produtos.

**Causas e resoluções:**

- **Incompatibilidade de configuração indisponível:** Se **[!UICONTROL Enable Product Listing Widgets]** estiver definido como **[!UICONTROL No]** e **[!UICONTROL Display Out of Stock Products]** estiver definido como **[!UICONTROL No]**, a API [!DNL Live Search] retornará produtos indisponíveis, mas a loja os removerá quando processar a página. Confirme se as alterações no status do estoque foram sincronizadas e limpe o cache de páginas do Commerce. Os resultados também são armazenados em cache por até 15 minutos. **[!UICONTROL Display Out of Stock Products]** não está disponível no [!DNL Adobe Commerce as a Cloud Service] Administrador. Consulte [Gerenciar produtos indisponíveis](manage-out-of-stock-products.md).
- **Um SKU foi alterado sem desabilitar o produto primeiro:** Consulte [O mesmo produto aparece mais de uma vez](#duplicate-results).

Para solucionar problemas, execute uma consulta do GraphQL diretamente no índice do catálogo e compare os resultados com o que a página da loja mostra. Consulte [GraphQL](graphql.md).

### O popover e a página de resultados mostram resultados diferentes {#popover-mismatch}

**Sintoma:** o popover e a página de resultados da pesquisa retornam resultados diferentes para a mesma consulta.

**Causa:** o popover e a página de resultados usam configurações ou caches diferentes. Em implantações híbridas ou personalizadas, elas também podem usar diferentes tecnologias de pesquisa. Consulte [Widgets de vitrine](storefront-widgets.md).

**Solução:** Confirme se ambos chamam [!DNL Live Search] da mesma forma e se nenhuma implementação de pesquisa herdada ou de fallback ainda está parcialmente ativa.

## Erros ao consultar {#errors}

Esses erros são retornados quando você consulta [!DNL Live Search], da loja ou diretamente pela API.

### Código de erro 1001: índice não encontrado {#error-1001}

**Causa:** O índice do produto para a consulta ainda não foi criado ou o direito ou a sincronização não foi concluída.

**Resolução:**

1. Confirme se o direito da sua conta está ativo.
1. Confirme se os dados do catálogo e os metadados do atributo foram sincronizados com êxito.
1. Se o problema persistir após o tempo de sincronização esperado, entre em contato com o suporte com a ID do ambiente e a consulta exata. Para sincronizar tempos, consulte [Indexação](indexing.md).

### Código de erro 1002: erro de execução de pesquisa {#error-1002}

**Causa:** os metadados do atributo não correspondem à configuração da faceta desse atributo. Por exemplo, o tipo de dados ou de filtro é diferente.

**Resolução:**

1. No Admin, vá para **[!UICONTROL Marketing]** > _[!UICONTROL SEO & Search]_>**[!UICONTROL Live Search]**>**[!UICONTROL Faceting]**.
1. Comparar a configuração da faceta com os metadados de atributo dos atributos envolvidos.
1. Se você encontrar uma incompatibilidade, como numérico, multisseleção, entrada de front-end ou tipo de dados, remova o atributo das facetas, adicione-o novamente e publique.
1. Aguarde pelo menos 15 minutos antes de consultar novamente.
1. Se o problema afetar exibições de loja específicas, repita essas etapas para cada exibição de loja.

### &quot;A ID do cliente é inválida&quot; ou erros de chave de API {#api-key-errors}

**Causa:** a chave de API (`x-api-key`) não corresponde ao ambiente que você está chamando.

**Resolução:**

- Para o ponto de extremidade de produção (`catalog-service.adobe.io/graphql`), use o **[!UICONTROL Production Public Key]** do Commerce Services Connector.
- Para o ponto de extremidade da sandbox (`catalog-service-sandbox.adobe.io/graphql`), use o **[!UICONTROL Sandbox Public Key]**.

Confirme se a chave corresponde ao ambiente e teste novamente.

## Facetas e filtragem {#facets}

Esses problemas afetam quais facetas são exibidas e quantas opções são retornadas.

### Um atributo não aparece na lista de facetas {#attribute-missing-from-facets}

**Causa:** o atributo não pode ser filtrado ou seus metadados não foram sincronizados.

**Resolução:**

- Confirme se o atributo tem as seguintes propriedades da loja. Para obter instruções,
consulte [Adicionar uma faceta](facets-add.md).
  - **[!UICONTROL Use in Search]**: `Yes`
  - **[!UICONTROL Use in Layered Navigation]**: `Filterable (with results)`
  - **[!UICONTROL Use in Search Results Layered Navigation]**: `Yes`
- Confirme se os metadados do atributo foram sincronizados com êxito em [!DNL Catalog Service].

### Uma consulta de facetas não retorna facetas {#no-facets}

**Causa:** facetas não estão configuradas para a exibição de repositório ou os metadados do atributo não foram sincronizados.

**Resolução:**

- Confirme se as facetas estão configuradas para a exibição de armazenamento.
- Confirme se os metadados do atributo foram sincronizados com o serviço de indexação.

### As opções de facetas são limitadas a 100 {#facet-cap}

**Causa:** Por padrão, uma faceta retorna até 100 opções.

**Solução:** para aumentar o limite, abra um tíquete de suporte que descreva o tamanho do catálogo e o caso de uso. A Adobe avalia o impacto no desempenho antes de aumentá-lo em seu ambiente. Consulte [Limites e limites](boundaries-limits.md#facets).

## Tipos de produto {#product-types}

Alguns tipos de produtos exigem uma versão mínima do módulo de exportação de dados.

### Produtos agrupados e em pacote não aparecem corretamente {#bundle-grouped}

**Causa:** produtos agrupados e em pacote têm suporte, mas requerem o `commerce-data-export` versão 101.3.1 ou posterior.

**Solução:** Confirme sua versão do módulo e atualize-a, se necessário, antes de continuar com a solução de problemas.

## Alterações de configuração e sincronização de tempo {#sync-timing}

As alterações no Admin ou no catálogo levam tempo para atingir os resultados da pesquisa. Use esta seção quando uma alteração não for exibida conforme esperado.

### Uma alteração ainda não foi refletida nos resultados da pesquisa {#change-not-reflected}

**Causa:**

- Os resultados da pesquisa são armazenados em cache por até 15 minutos.
- Alterações nos metadados de atributos do produto, como configurações pesquisáveis, classificáveis ou filtráveis, e alterações em sinônimos exigem uma reindexação.

Quanto tempo leva cada tipo de alteração, consulte [Indexação](indexing.md).

**Solução:** para ignorar o cache enquanto você testa, siga um destes procedimentos:

- No Administrador [!DNL Live Search], use o painel **[!UICONTROL Test your rule]** ao adicionar uma regra.
- Passe o cabeçalho HTTP `Magento-Is-Preview: true`.

## Limites de merchandising e sinônimo {#limits}

[!DNL Live Search] limita o número de regras, sinônimos e atributos que você pode configurar.

### Você atingiu um limite de merchandising, sinônimo ou atributo {#limit-reached}

**Causa:** [!DNL Live Search] impõe limites padrão para proteger o desempenho em escala, por exemplo, 50 regras de merchandising de pesquisa e 200 sinônimos por exibição de loja. Outros limites se aplicam a eventos de classificação manuais por regra, a atributos classificáveis, filtráveis e pesquisáveis e a valores de facetas.

**Solução:** Se o tamanho do catálogo ou caso de uso exigir um limite maior, abra um tíquete de suporte que descreva seu catálogo e configuração. A Adobe avalia aumentos caso a caso. Consulte [Limites e limites](boundaries-limits.md).

## Perguntas frequentes {#faq}

+++Posso combinar uma estratégia de classificação inteligente, como Mais comprados, com uma opção de classificação manual?

Não. Estratégias de classificação inteligentes não podem ser combinadas com opções de classificação regulares.

+++

+++Posso criar uma ordem de classificação manual em um atributo, por exemplo, para mostrar as principais marcas primeiro em vez de alfabeticamente?

Não. A ordem de classificação manual em um atributo não é suportada no momento.

+++

+++Posso desabilitar [!DNL Live Search] em páginas de categoria e usá-lo apenas para a página de pesquisa?

Não. [!DNL Live Search] aplica merchandising de categoria por padrão sempre que está habilitado. Consulte [Merchandising de categoria](category-merch.md).

+++

+++O [!DNL Live Search] suporta inventário de várias origens?

Sim. O [!DNL Live Search] 4.0.0 e versões posteriores oferecem suporte ao Inventory management (anteriormente conhecido como Inventário MultiSource ou MSI) quando a versão do `commerce-data-export` for a 102.2.0 ou posterior. Consulte as [notas de versão](release-notes.md).

+++

+++O widget PLP e o popover usam a mesma fonte de dados?

Não. O popover usa o serviço de pesquisa diretamente. O widget PLP usa o Serviço de vitrine de catálogo, que fornece mais dados, como nomes de categorias e informações de variantes, ao custo de uma latência ligeiramente maior. Consulte [Widgets de vitrine](storefront-widgets.md).

+++

+++Quanto tempo leva a classificação inteligente para refletir o novo comportamento do comprador?

Os sinais de classificação inteligentes, como *Mais comprados* e *Mais visualizados*, dependem da atividade do comprador, que é coletada por meio de eventos e processada várias vezes ao dia. Aguarde vários dias ou semanas de tráfego representativo antes de avaliar o impacto.

+++

## Mais ajuda {#more-help}

Para obter mais informações sobre solução de problemas, consulte os seguintes artigos da knowledge base:

- [Catálogo [!DNL Live Search] não sincronizado](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)
- [A classificação do painel e do resultado da pesquisa [!DNL Live Search] está incorreta](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect)
- [[!DNL Live Search] facetas não estão classificadas alfabeticamente](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted)

Se precisar de mais ajuda, contate o [Suporte da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).
