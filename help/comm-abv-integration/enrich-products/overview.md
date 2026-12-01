---
title: Visão geral do enriquecimento
description: Saiba como encontrar oportunidades para o Commerce no [!DNL Adobe Brand Visibility], ler suas métricas e estados de sugestão e comparar o catálogo de produtos e o enriquecimento da página de detalhes do produto.
role: Admin, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '275'
ht-degree: 0%
---
# Visão geral do enriquecimento

Depois de [conectar um catálogo de comércio](../connect-to-abv/overview.md), [!DNL Adobe Brand Visibility] fornece duas oportunidades para a Commerce:

| Oportunidade | O que faz | Para onde vão as alterações aprovadas |
| --- | --- | --- |
| [Enriquecimento do catálogo de produtos](enrich-product-catalog.md) | Sugere nomes e descrições de produtos mais claros, onde a cópia é fina, vaga ou inconsistente. | Seu catálogo. O destino depende da sua [origem do catálogo](../overview.md#supported-sources). |
| [Enriquecimento da página de detalhes do produto](enrich-product-detail-pages.md) | Identifica os detalhes do produto que os agentes de IA não podem acessar na loja. | Servido para agentes de IA na borda da CDN por meio de [Otimizar na Edge](https://experienceleague.adobe.com/pt-br/docs/brand-visibility/using/resources/optimize-at-edge/overview). A loja voltada para o comprador permanece inalterada. |

## Abrir oportunidades no Commerce {#open-opportunities}

1. No painel esquerdo de [!DNL Adobe Brand Visibility], clique em **[!UICONTROL Opportunities]**.
1. Clique em **[!UICONTROL Commerce Opportunity]**.
1. Selecione **[!UICONTROL Product Catalog Enrichment]** ou **[!UICONTROL Product Detail Page Enrichment]**.

![Filtro de oportunidades e tipos de otimização para o Commerce](../assets/abv-opportunities.png)

## Métricas de oportunidade {#metrics}

| Oportunidade | O que está listado |
| --- | --- |
| Enriquecimento do catálogo de produtos | URLs avaliados quanto à qualidade do enriquecimento |
| Enriquecimento da página de detalhes do produto | Páginas de produto com lacunas de visibilidade de dados de catálogo |

Ambas as exibições incluem **Tráfego de agente**, que relata visitas e interações iniciadas por agentes de IA.

## Estados sugeridos {#suggestion-states}

Ambas as oportunidades organizam sugestões para essas exibições:

| Exibir | Contém |
| --- | --- |
| [!UICONTROL Current Suggestions] | Itens novos ou ativos para revisão. |
| [!UICONTROL Fixed Suggestions] | Itens implantados ou resolvidos. O enriquecimento do catálogo de produtos mostra o status **[!UICONTROL Applied]**. O enriquecimento da página de detalhes do produto mostra o status **[!UICONTROL Optimized]** e uma ação **[!UICONTROL View Live]**. |
| [!UICONTROL Ignored Suggestions] | Itens que você escolheu não endereçar. |

Uma sugestão de catálogo implantada é marcada como **[!UICONTROL Stale]** quando o valor do catálogo ao vivo não corresponde mais à sugestão, por exemplo, após uma importação ou edição manual no Administrador. Consulte [Substituições e assimilação do catálogo](enrich-product-catalog.md#overrides-ingestion).

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

Para ver as etapas de revisão, implantação e reversão na interface [!DNL Adobe Brand Visibility], consulte a [[!DNL Adobe Brand Visibility] documentação de oportunidades](https://experienceleague.adobe.com/pt-br/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog).
