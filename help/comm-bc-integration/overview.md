---
title: Visão geral da integração do [!DNL Adobe Brand Concierge]
description: Saiba como o [!DNL Adobe Brand Concierge] usa o Servidor MCP do Shopper para trazer o catálogo [!DNL Adobe Commerce] para a descoberta e comparação conversacional de produtos.
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
source-git-commit: 388fee81e7fc03e96b95944e5a851389c9832010
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 1%
---

# Visão geral da integração do [!DNL Adobe Brand Concierge]

O [!DNL Adobe Brand Concierge] é um aplicativo do Adobe para criar experiências de conversação sobre marcas no seu site. Os compradores fazem perguntas em linguagem natural e [!DNL Adobe Brand Concierge] responde com o conteúdo e os produtos da sua marca. Para obter mais informações, consulte a [[!DNL Adobe Brand Concierge] documentação](https://experienceleague.adobe.com/pt-br/docs/brand-concierge/content/home).

[!DNL Adobe Commerce] integra-se com [!DNL Adobe Brand Concierge] para:

- Disponibilizar catálogos de produtos grandes e complexos para detecção e envolvimento personalizados.
- Forneça dados precisos de preços e inventário em tempo real, para que os compradores possam tomar decisões de compra bem fundamentadas.
- Conversão sem fricção de unidade com check-out no contexto ([próximo](#upcoming)).
- Crie fidelidade à marca a longo prazo com suporte pós-compra e recomendações futuras ([próximos](#upcoming)).

Com essa integração, os compradores podem encontrar produtos em seu catálogo e compará-los na conversa usando os dados de produto em tempo real.

>[!IMPORTANT]
>
>A interface do compositor [!DNL Adobe Brand Concierge] pode configurar a conexão somente para [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local. Se você usa o [!DNL Adobe Commerce as a Cloud Service] ou o [!DNL Adobe Commerce Optimizer], não configure a conexão você mesmo. Entre em contato com o gerente de conta do [!DNL Adobe Commerce], e a equipe de implementação do Adobe configura a conexão para você.

## Como funciona a integração {#how-it-works}

[!DNL Adobe Brand Concierge] se conecta a [!DNL Adobe Commerce] por meio do [Servidor MCP do consumidor](/help/shopper-mcp/overview.md). O Brand Concierge usa as ferramentas do Protocolo de contexto de modelo (MCP) do servidor para recuperar dados de catálogo. Ele não chama as APIs REST ou GraphQL subjacentes diretamente.

[!DNL Adobe Brand Concierge] organiza o que seu agente pode fazer em *habilidades*. Cada habilidade do Commerce usa uma ou mais ferramentas do servidor MCP do consumidor.

![[!DNL Adobe Commerce] se conecta a [!DNL Adobe Brand Concierge] por meio do Servidor MCP do Shopper](assets/comm-smcp-bc.png){width="500" zoomable="yes"}

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## Competências disponíveis {#skills}

| Habilidade | O que ele faz para os compradores | Ferramentas de servidor MCP do consumidor |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | Localiza produtos por palavra-chave ou atributo, pesquisa variantes e retorna os detalhes completos de um produto. | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | Compara dois ou mais produtos lado a lado. | `product_data` |

A descoberta de catálogo usa ferramentas de pesquisa, portanto, [!DNL Live Search] deve ser configurado. Consulte [pré-requisitos do Shopper MCP Server](/help/shopper-mcp/prerequisites.md#live-search).

A habilidade Descoberta de catálogo usa ferramentas de pesquisa para encontrar produtos no catálogo do Commerce. Essas ferramentas dependem do [!DNL Live Search], que deve ser configurado antes de você usar a habilidade. Consulte [pré-requisitos do Shopper MCP Server](/help/shopper-mcp/prerequisites.md#live-search).

## Futuros recursos {#upcoming}

A Adobe planeja adicionar esses recursos à integração do Commerce para [!DNL Adobe Brand Concierge]:

- Carrinho em conversa e check-out
- Suporte pós-compra
- Recomendações do produto

Por enquanto, os compradores concluem as compras em sua loja. Quando estiver pronto para comprar, o [!DNL Adobe Brand Concierge] vincula o item à página do produto, onde é possível adicioná-lo ao carrinho e fazer check-out.

## Próxima etapa {#next-step}

[Conectar [!DNL Adobe Brand Concierge] ao Commerce](connect.md)
