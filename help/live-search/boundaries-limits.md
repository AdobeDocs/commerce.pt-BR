---
title: Limites e limites
description: Saiba mais sobre os limites do [!DNL Live Search] para garantir que ele atenda às necessidades da sua empresa.
role: Admin, Developer
exl-id: 28b8d98f-0784-4c4d-b382-81c01838e0de
TQID: https://experienceleague.adobe.com/QIKvaTUGLWd6yw6cEAyDkP9tCgEcJHLdiwpZDtx1-p4
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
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
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 972fd39b5fea0a15f33cb9035cc796ff061bf511
workflow-type: tm+mt
source-wordcount: '1471'
ht-degree: 0%
---
# Limites e limites

Quando se trata de pesquisa no site, o Adobe Commerce oferece opções. Para garantir que o [!DNL Live Search] e o [!DNL Catalog Service] atendam às necessidades da sua empresa, analise os seguintes limites e limites. Se você precisar de recursos de pesquisa avançada, como pesquisa de conteúdo, BYOA (traga seu próprio algoritmo) ou merchandising baseado em atributos, considere uma solução de pesquisa de terceiros.

## Geral

- O adaptador de pesquisa foi [descontinuado](release-notes.md#live-search-400) a partir de [!DNL Live Search] 4.0.0. O Widget da página de listagem de produtos (PLP) é a solução com suporte para todas as implementações do [!DNL Live Search] que estão por vir. O Adaptador de Pesquisa receberá apenas atualizações relacionadas à segurança. Consulte o [guia de migração](migrate-to-plp.md) para obter informações sobre como migrar para o widget PLP.
- O módulo [Pesquisa Avançada](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/catalog/search/search) é desabilitado quando [!DNL Live Search] é instalado e o link Pesquisa Avançada no rodapé da loja é removido.
- Não há suporte para o [Preço da camada](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/products/pricing/product-price-tier) no campo [!DNL Live Search] e no Widget de página de listagem de produtos.
- Os preços dos produtos incluem IVA (imposto sobre valor agregado), mas [!DNL Live Search] não pode exibir o IVA como um valor separado.
- A pesquisa de conteúdo (páginas e blocos do CMS) não é compatível.
- O número máximo de resultados que podem ser paginados é 10.000. Para garantir que os compradores não precisem usar paginação profunda quando uma categoria ou resultado de pesquisa incluir um grande número de produtos, forneça maneiras significativas de filtrar produtos.
- Há um limite rígido de 1 MB por atributo, incluindo descrição e atributos personalizados.
- O adaptador de pesquisa não oferece suporte a atributos de produto criados com um modelo de origem personalizado e usados como facetas. Para oferecer suporte a esta funcionalidade, você deve usar o [Widget de página de listagem de produtos](plp-styling.md).
- Não há suporte para tipos de produto personalizados.
- Atributos personalizados criados programaticamente com `"is_user_defined": false` não são suportados.
- Você pode filtrar os resultados usando as condições &quot;inicia com&quot; ou &quot;contém&quot; com algumas limitações, conforme descrito na [documentação do desenvolvedor](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#limitations).
- Você só pode acompanhar métricas de desempenho no último ano.
- Se uma consulta de pesquisa contiver várias palavras, o espaço em branco entre as palavras fará com que elas sejam tratadas como termos de pesquisa separados. Use [sinônimos](./synonyms.md) se desejar considerar as consultas de pesquisa de várias palavras.
- [!DNL Live Search] não dá suporte a [redirecionamentos de termo de pesquisa](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/catalog/search/search-terms) nativamente. Implemente redirecionamentos usando o Fastly ou outra configuração personalizada.

## Indexação

- [!DNL Live Search] [indexa](indexing.md) até um total de 450 atributos de produto por exibição de loja. Esses atributos são distribuídos da seguinte maneira:
  - 50 atributos classificáveis
  - 200 atributos filtráveis
  - 200 atributos pesquisáveis
- [!DNL Live Search] indexa somente produtos do banco de dados do Adobe Commerce.
- As páginas do CMS não são indexadas.
- Os atributos SKU, nome e categoria podem ser pesquisados por padrão e não podem ser excluídos da pesquisa. Cancele a atribuição dos produtos às categorias se eles não forem destinados a essas categorias.

## Facetas

- Por padrão, você pode configurar até 100 atributos filtráveis como facetas. Os comerciantes qualificados podem solicitar um aumento máximo de 500 facetas por meio do [Suporte da Adobe](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"}; a aprovação está sujeita à qualificação e avaliação de desempenho.
- Dentro de uma faceta, um máximo de 100 grupos podem ser retornados. Se você precisar retornar mais de 100 compartimentos, [crie um tíquete de suporte](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) para que a Adobe possa analisar o impacto no desempenho e determinar se é viável aumentar esse limite no seu ambiente.
- Os aspectos dinâmicos podem causar problemas de desempenho em índices grandes e índices com alta ordinalidade. Se você tiver criado facetas dinâmicas e notar qualquer deterioração de desempenho ou carregamento de página sem erros de tempo limite, tente alterar suas facetas para fixado para determinar se isso resolve seu problema de desempenho.
- O status do estoque (`quantity_and_stock_status`) não tem suporte como uma faceta. Em [!DNL Adobe Commerce] na infraestrutura de nuvem e no local, você pode definir [!UICONTROL Display Out of Stock Products] = [!UICONTROL No] no Administrador para filtrar produtos indisponíveis. Esta funcionalidade tem suporte nativo no módulo [PLP Widget](plp-styling.md). A configuração não está disponível no Administrador [!DNL Adobe Commerce as a Cloud Service]; portanto, use um filtro de API `inStock`. Para obter detalhes, consulte [Gerenciar produtos indisponíveis](manage-out-of-stock-products.md).
- Atributos de tipo de data não são suportados como uma faceta.
- Quaisquer alterações feitas nos metadados do atributo após esse atributo ser adicionado como uma faceta não serão refletidas na faceta.
- Você pode ter até 50 atributos classificáveis e 200 atributos pesquisáveis.

## Query

- [!DNL Live Search] usa um [ponto de extremidade do GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/) exclusivo para as consultas a fim de oferecer suporte a recursos como facetas dinâmicas e search-as-you-type. Embora semelhante à [API do GraphQL](https://developer.adobe.com/commerce/webapi/graphql/), há algumas diferenças e alguns campos não são totalmente compatíveis.
- O número máximo de resultados que podem ser retornados em uma consulta de pesquisa é 10.000.
- O número máximo de resultados por página é 100.
- Não é possível filtrar resultados usando um atributo de tipo de data.

>[!NOTE]
>
>A classificação por posição requer um filtro `categoryPath` ou `categoryIds` válido para estar ativo. [Saiba mais](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#error-handling-for-categorypath-and-categoryids).

## Pesquisar merchandising

- O número máximo de [regras](rules.md) de merchandising por exibição de loja é 50.
- O número máximo de condições por regra é 10.
- O número máximo de eventos por regra é 25.
- As regras e os produtos classificados manualmente são aplicados aos resultados da pesquisa quando a ordem de classificação padrão, &quot;Classificar por: Mais relevante&quot;, é selecionada. Se um comprador alterar a ordem de classificação, as regras e as classificações manuais não estarão mais em vigor.
- Para evitar resultados imprevisíveis em respostas paginadas, o número de produtos fixados não deve exceder o tamanho de página solicitado.

## Sinônimos

- [!DNL Live Search] pode gerenciar até 200 [sinônimos](synonyms.md) por exibição de armazenamento.

## Merchandising de categoria

- É possível criar uma regra por categoria para cada exibição de loja.
- O número máximo de condições por regra é 10.
- O número máximo de eventos por regra é 25.
- As regras são aplicadas quando uma categoria específica é aberta na loja e uma regra existe para essa categoria. Para regras de merchandising por categoria, a ordem de classificação padrão é &quot;Classificar por: Posição&quot;. Se um comprador alterar a ordem de classificação, todos os produtos ocultos, fixados e enterrados não serão mais classificados.

## Permissões B2B e de categoria

- Os produtos não serão exibidos se não forem adicionados a um catálogo compartilhado padrão.
- Para restringir grupos de clientes usando [permissões de categoria](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/categories/category-permissions):
  - Os produtos devem ser atribuídos à categoria raiz. (**Observação:** é possível remover essa limitação atualizando a extensão Exportação de dados SaaS para a versão 103.4.0+. Consulte [Gerenciar a extensão de exportação de dados](../data-export/manage-extension.md).
  - O grupo de clientes &quot;Não conectado&quot; deve receber permissões de navegação &quot;Permitir&quot;.
  - Para restringir produtos ao grupo de clientes &quot;Não conectado&quot;, vá para cada categoria e defina as permissões para cada [grupo de clientes](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage).
- No momento, não há suporte pronto para uso para B2B com o widget PLP no PWA Studio. No entanto, você pode [usar a API](install.md#pwa-support) para implementar essa funcionalidade.
- Os aspectos da categoria em [!DNL Live Search] podem exibir categorias que não podem ser exibidas para um [grupo de clientes](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage) específico.
- O [!DNL Live Search] pode oferecer suporte a até 1.000 grupos de clientes.

## [!DNL Storefront popover]

- O [[!DNL popover]](storefront-popover.md) está disponível somente para lojas que usam o tema *Luma* ou um tema personalizado baseado no *Luma*. As navegações estruturais na página de resultados da pesquisa não têm o estilo *Luma*.
- O [!DNL popover] não oferece suporte ao tema *Em branco*.
- Não há suporte para [!DNL popover] no formulário de Pedido rápido.
- As listas de desejos e as comparações de produtos não são compatíveis.
- O símbolo de moeda para o sol peruano (PEN) não é suportado.

## Solução de problemas

Para obter ajuda com a solução de problemas comuns em [!DNL Live Search], consulte os seguintes artigos da base de dados de conhecimento:

- [[!DNL Live Search] catálogo não sincronizado](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync) - Fornece soluções para quando os dados do catálogo de produtos não estão sendo sincronizados corretamente entre sua loja da Adobe Commerce e o serviço Live Search. Este artigo aborda como verificar o status da sincronização, identificar erros de sincronização e resolver problemas de sincronização de dados.
- [[!DNL Live Search] a classificação do painel e dos resultados da pesquisa está incorreta](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect) - Resolve os problemas em que os resultados da pesquisa ou as métricas de desempenho exibidas no painel do Live Search não são exibidos conforme esperado. Este artigo explica como solucionar problemas de discrepâncias de classificação e inconsistências de dados do painel.
- [[!DNL Live Search] as facetas não estão classificadas alfabeticamente](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted) - Resolve o problema em que os valores das facetas aparecem em uma ordem inesperada em vez de alfabeticamente. Este artigo fornece etapas para configurar e corrigir o comportamento de classificação de facetas na loja.

Se precisar de assistência adicional, contate o [suporte](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).
