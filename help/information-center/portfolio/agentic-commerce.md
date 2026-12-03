---
title: Recursos do Commerce
description: Explore os recursos comerciais de agente do [!DNL Adobe Commerce] para descoberta de produtos de IA, compras conversacionais, enriquecimento de dados do produto e visibilidade da marca.
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: ec73dddeedc88f1908443740c07f58593cf94c52
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# Recursos de comércio agênico

O Agentic commerce usa agentes de IA para ajudar os compradores a descobrir e avaliar produtos e avançar em direção a uma compra. Os compradores podem delegar partes de uma tarefa e assumir o controle quando precisam tomar uma decisão. Os recursos do [!DNL Adobe Commerce] oferecem suporte a diferentes partes desta jornada por meio de conexões de agente, compras conversacionais, enriquecimento de dados do produto e visibilidade da marca. As ações disponíveis dependem do produto e da implantação.

## Conectar agentes de IA

O Servidor MCP do Comprador [!DNL Adobe Commerce], baseado no Protocolo MCP, expõe as funções de catálogo e vitrine do [!DNL Adobe Commerce] como ferramentas para clientes de IA compatíveis. Os agentes podem usar essas ferramentas para pesquisar produtos, recuperar detalhes do produto e gerenciar carrinhos onde houver suporte. Isso permite que os clientes usem [!DNL Adobe Commerce] sem chamar suas APIs REST ou GraphQL diretamente. As ferramentas disponíveis dependem da implantação e da configuração do locatário.

Saiba mais sobre o [Servidor MCP do consumidor](../../shopper-mcp/overview.md).

## Suporte a compras conversacionais

O [!DNL Brand Concierge] pode usar as ferramentas de Servidor MCP do Shopper para descoberta e comparação de produtos. A assimilação de catálogo disponibiliza informações do produto para [!DNL Brand Concierge], enquanto o Servidor MCP do Comprador fornece ferramentas para pesquisar o catálogo e recuperar detalhes do produto. Na integração atual do [!DNL Adobe Commerce], os compradores continuam à loja para adicionar produtos ao carrinho e concluir o check-out.

Saiba mais sobre a [[!DNL Brand Concierge] integração com o Commerce](../../comm-bc-integration/overview.md).

## Melhorar o visibilidade da marca

[!DNL AI Product Discovery] é um recurso [!DNL Adobe Commerce] nativo que enriquece as informações do produto para descoberta de IA. O Enriquecimento da Página de detalhes do produto (PDP) prepara fatos de produtos estruturados, como atributos, variantes, opções, relacionamentos de categoria, preços e disponibilidade, para rastreadores de IA. Ele usa [!DNL Optimize at Edge] sem alterar a vitrine para o comprador. O Enriquecimento de catálogo melhora os nomes e as descrições dos produtos para alinhar-se à intenção do comprador. Os comerciantes podem revisar e aprovar sugestões antes de aplicá-las ao catálogo [!DNL Adobe Commerce], e as regras de governança da marca podem orientar a cópia sugerida. Saiba mais sobre [[!DNL AI Product Discovery]](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/ai-product-discovery/guide-overview).

O [!DNL Adobe Brand Visibility] é uma integração com o [!DNL Adobe Commerce] que ajuda os comerciantes a revisar as oportunidades de visibilidade da marca e do produto nas experiências de descoberta de IA. A integração varia de acordo com a arquitetura do catálogo. Os comerciantes podem conectar um catálogo [!DNL Adobe Commerce] diretamente ou usar [!DNL Adobe Commerce Optimizer] como intermediário para catálogos de terceiros. Saiba mais sobre a [[!DNL Adobe Brand Visibility] integração com o Commerce](../../comm-abv-integration/overview.md).

## Como os recursos se encaixam

Esses recursos oferecem suporte a diferentes estágios da jornada do cliente. A Descoberta de Produtos de IA e o [!DNL Adobe Brand Visibility] ajudam os comerciantes a preparar informações sobre produtos e melhorar a visibilidade do produto nas experiências de descoberta de IA. O Servidor MCP do Comprador expõe as funções [!DNL Adobe Commerce] com suporte para agentes, e o [!DNL Brand Concierge] usa dados do produto e ferramentas do Servidor MCP do Comprador para oferecer suporte à descoberta conversacional de produtos. Juntos, eles oferecem suporte à detecção e ao engajamento para ajudar os clientes a encontrar e comprar produtos em sua loja.

Para obter orientação mais ampla sobre arquitetura, consulte [Criar uma plataforma de comércio para compradores e agentes de IA](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md).
