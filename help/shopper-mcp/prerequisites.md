---
title: Pré-requisitos do servidor MCP do consumidor
description: Revise os serviços da Commerce, os dados do catálogo e os requisitos de acesso para conectar sua implantação do [!DNL Adobe Commerce] ao Servidor MCP do Shopper.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 7d7310758c3dcf9b4564a31e548b3f9dd5bc213b
workflow-type: tm+mt
source-wordcount: '614'
ht-degree: 1%
---

# Pré-requisitos

O servidor MCP do consumidor responde a solicitações com serviços da Commerce, como serviços de catálogo, pesquisa e recomendações. Os serviços configurados e como dependem da implantação. Para cada implantação, os serviços necessários aos casos de uso devem ser configurados e estar em uso. Não basta instalar ou incluir um serviço.

Complete as etapas a seguir na ordem.

## Etapa 1: identificar o tipo de implantação {#deployment}

| Implantação | Serviços da Commerce | O que você configurou |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | Incluído | Ignorar [Etapa 2](#catalog-data). [Configure os serviços](#services) necessários para seus casos de uso. |
| [!DNL Adobe Commerce Optimizer] | Incluído | Ignorar [Etapa 2](#catalog-data). [Configure os serviços](#services) necessários para seus casos de uso. |
| [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local | Instalado separadamente | [Disponibilize dados de catálogo](#catalog-data) e [configure os serviços](#services) necessários para seus casos de uso. |

## Etapa 2: Disponibilizar dados de catálogo {#catalog-data}

Esta etapa se aplica somente a [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local. Escolha uma opção:

| Opção | Quando usá-lo |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | Você já usa o [!DNL Catalog Service] ou planeja usá-lo. |
| [Módulo de habilitação do Catálogo MCP do Comprador](install-enablement-module.md) | Você deseja exportar os dados do catálogo para [!DNL Adobe Commerce] serviços SaaS sem configurar [!DNL Catalog Service]. |

>[!IMPORTANT]
>
>O módulo de ativação do Catálogo MCP do consumidor compartilha informações de catálogo, incluindo produtos, atributos, preços e categorias, com os serviços SaaS da Adobe. Antes de instalá-lo, confirme se sua organização aprova esse compartilhamento de dados.

## Etapa 3: configurar os serviços necessários {#services}

Peça ao administrador do Commerce para configurar cada serviço necessário aos casos de uso:

| Serviço | O que ele possibilita | Usado por |
| --- | --- | --- |
| Dados do catálogo: [[!DNL Catalog Service]](/help/catalog-service/overview.md) ou o [módulo de habilitação do Catálogo MCP do Shopper](#catalog-data) ([!DNL Adobe Commerce] na infraestrutura de nuvem ou no local). Incluído em [!DNL Adobe Commerce as a Cloud Service] e [!DNL Adobe Commerce Optimizer]. | Dados de produto, categoria e variante | Todas as ferramentas de detecção de produtos |
| [[!DNL Live Search]](/help/live-search/overview.md) ([!DNL Adobe Commerce]) ou [Descoberta de produto](/help/optimizer/merchandising/rules/overview.md) ([!DNL Adobe Commerce Optimizer]) | Pesquisa de produtos, aspectos de pesquisa e pesquisa de categorias | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. Consulte [Etapa 4](#live-search). |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) ([!DNL Adobe Commerce]) ou [Recomendações](/help/optimizer/merchandising/recommendations/overview.md) ([!DNL Adobe Commerce Optimizer]) | Recomendações do produto | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md) ([!DNL Adobe Commerce] na infraestrutura de nuvem ou no local, [!DNL Adobe Commerce as a Cloud Service]) | Pagamentos de carteira, como [!DNL Google Pay] | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. Consulte [Configurar [!DNL Google Pay]](payments-integration.md). |

## Etapa 4: configurar pesquisa {#live-search}

A forma como as ferramentas de pesquisa se comportam depende da configuração da pesquisa:

| Sua configuração de pesquisa | Resultado |
| --- | --- |
| [!DNL Live Search] ou Descoberta de Produto configurada | O servidor MCP do consumidor usa a configuração da pesquisa, incluindo aspectos, classificação e regras de merchandising. Os agentes de IA retornam os mesmos resultados que os compradores veem em sua loja. |
| Nenhum serviço de pesquisa está configurado | O servidor MCP do consumidor retorna a uma pesquisa básica. Os resultados podem ser diferentes de sua loja. |
| Você usa outro provedor de pesquisa, como o [!DNL Algolia] | Você não precisa configurar [!DNL Live Search]. Traga as APIs do seu provedor para o Servidor MCP do Shopper com [ferramentas personalizadas](custom-tools/create-server.md), que estão em [acesso antecipado](early-access.md). |

Para obter resultados consistentes, configure o [!DNL Live Search] no Administrador do Commerce, mesmo que a loja não o use.

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## Etapa 5 (opcional): instalar o módulo de ativação de autenticação MCP do consumidor {#authentication}

Instale este módulo somente se os agentes precisarem agir para compradores conectados, por exemplo, para check-out autenticado, e somente no [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local. O módulo não fornece dados de catálogo. Consulte [Quando você precisar deste módulo](authentication/install-module.md#when-needed).

- [!DNL Adobe Commerce as a Cloud Service] inclui os recursos do módulo. Vá para [Configurar autenticação do comprador](authentication.md).
- [!DNL Adobe Commerce Optimizer] não usa o módulo. Consulte [Configurar autenticação do comprador para o Adobe Commerce Optimizer](authentication/aco-merchant.md).

## Obter acesso {#request-access}

A descoberta de produtos e o gerenciamento de carrinho estão disponíveis no geral. As ferramentas de check-out e personalizadas estão disponíveis para clientes que participam do programa de acesso antecipado. Para ingressar, consulte [Acesso antecipado](early-access.md).

O Adobe atribui um endpoint e detalhes de conexão para seu locatário e ambiente. Para obtê-los, contate o representante do [!DNL Adobe Commerce]. Teste em um ambiente de não produção antes de usar a produção.

## Próximas etapas {#next-step}

| Implantação | Próxima etapa |
| --- | --- |
| [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local | Se você escolher o módulo na Etapa 2, [instale o módulo de habilitação do Catálogo MCP do Shopper](install-enablement-module.md). Para compradores conectados, [instale o módulo de habilitação de Autenticação MCP do Comprador](authentication/install-module.md). Em seguida, [conecte-se ao Servidor MCP do Shopper](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | Para compradores conectados, [configure a autenticação do comprador](authentication.md). Em seguida, [conecte-se ao Servidor MCP do Shopper](connect.md). |
| [!DNL Adobe Commerce Optimizer] | [Conectar-se ao Servidor MCP do Shopper](connect.md). |
