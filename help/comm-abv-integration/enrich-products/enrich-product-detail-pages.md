---
title: Enriquecimento da página de detalhes do produto
description: Saiba como o [!DNL Adobe Brand Visibility] usa seu catálogo conectado para encontrar detalhes do produto ocultos dos agentes de IA e fornecer páginas de produto enriquecidas na borda do CDN.
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 0%
---

# Enriquecimento da página de detalhes do produto

A oportunidade de enriquecimento da página de detalhes do produto (PDP) encontra páginas de produto nas quais os agentes de IA não podem acessar todos os detalhes do produto disponíveis no catálogo conectado. Ele compara o conteúdo da loja que os agentes de IA podem ler com os dados do catálogo e as superfícies com atributos, variantes e características do produto ausentes.

Quando você implanta uma otimização de PDP, ela é entregue por meio da [Otimização na Edge](https://experienceleague.adobe.com/pt-br/docs/brand-visibility/using/resources/optimize-at-edge/overview), na borda da CDN, e entregue somente aos agentes de IA. Os compradores veem suas páginas inalteradas e o catálogo, o código da loja e o back-end do comércio não são modificados.

O enriquecimento de PDP funciona da mesma maneira para cada [origem do catálogo](../overview.md#supported-sources).

Para revisar e implantar sugestões, consulte [Enriquecer páginas de detalhes do produto](https://experienceleague.adobe.com/pt-br/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages) na documentação do [!DNL Adobe Brand Visibility].

## Verificar uma otimização implantada {#verify}

1. Em [!DNL Adobe Brand Visibility], abra a oportunidade e vá para **[!UICONTROL Fixed Suggestions]**.
1. Localize a página com o status **[!UICONTROL Optimized]** e clique em **[!UICONTROL View Live]**.
1. Verifique a página do produto voltada para o consumidor para confirmar que ela não foi alterada.

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## Reverter uma otimização {#rollback}

Reverter a otimização em [!DNL Adobe Brand Visibility]. A borda do para de fornecer a versão enriquecida e os agentes de IA recebem sua página original.
