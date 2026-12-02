---
title: Enriquecimento do catálogo de produtos
description: Saiba como o [!DNL Adobe Brand Visibility] enriquece nomes e descrições de produtos, como verificar as atualizações no catálogo e como outros processos de assimilação interagem com eles.
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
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
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---

# Enriquecimento do catálogo de produtos

A oportunidade de enriquecimento do catálogo de produtos encontra produtos cujos nomes e descrições são muito genéricos, muito técnicos ou muito ambíguos para serem interpretados por grandes modelos de linguagem (LLMs). [!DNL Adobe Brand Visibility] usa os dados do catálogo conectado para gerar sugestões mais claras e intencionais.

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

Para revisar e implantar sugestões, consulte [Enriquecer catálogo de produtos](https://experienceleague.adobe.com/pt-br/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog) na documentação do [!DNL Adobe Brand Visibility]. Esta página explica o que acontece no catálogo após a implantação.

## Para onde vai o enriquecimento implantado {#where-enrichment-goes}

| Origem do catálogo | Resultado |
| --- | --- |
| [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local, ou [!DNL Adobe Commerce as a Cloud Service] | O nome e a descrição enriquecidos são aplicados ao produto no catálogo [!DNL Adobe Commerce]. |
| [!DNL Adobe Commerce Optimizer] | Os valores enriquecidos são armazenados na camada [!DNL Adobe Brand Visibility]. O catálogo base permanece inalterado. |
| Plataforma de comércio de terceiros | Os valores enriquecidos são armazenados na camada [!DNL Adobe Brand Visibility] em [!DNL Adobe Commerce Optimizer]. Sua [integração sync-back](../connect-to-abv/third-party/sync-back.md) grava-as na sua plataforma. |

## Verificar atualizações do catálogo {#verify-catalog-updates}

Depois de implantar um enriquecimento no [!DNL Adobe Brand Visibility], verifique o produto no catálogo.

### Catálogo [!DNL Adobe Commerce] {#verify-commerce}

Estas etapas se aplicam a [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local e a [!DNL Adobe Commerce as a Cloud Service].

1. Entre com o Administrador [!DNL Adobe Commerce].
1. Vá para **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Procure o SKU, usando filtros e o seletor de exibição de loja, conforme necessário.
1. Abra o produto no modo de edição.

   O formulário do produto mostra o nome do produto enriquecido.

   ![Campo de nome do produto após [!DNL Adobe Brand Visibility] enriquecimento](../assets/abv-admin-name.png)

1. Expanda **[!UICONTROL Content]** e localize o campo de descrição.

   Se você implantou alterações de descrição, a descrição enriquecida é exibida.

   ![Campo de descrição após [!DNL Adobe Brand Visibility] enriquecimento](../assets/abv-admin-description.png)

Para manter um valor inserido manualmente em vez do enriquecimento, selecione **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]** ou **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**.

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

Leia o produto em uma exibição de catálogo que inclui a camada [!DNL Adobe Brand Visibility]. A resposta retorna o catálogo base com o nome enriquecido e a descrição mesclados em. Para obter um exemplo de consulta, consulte [Ler o produto enriquecido](../connect-to-abv/third-party/sync-back.md#build-sync-back-app).

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### Plataforma de comércio de terceiros {#verify-third-party}

1. Verifique os valores enriquecidos em [!DNL Adobe Commerce Optimizer], conforme descrito na seção anterior.
1. Confirme se a integração sync-back recebeu o evento de catálogo e gravou os valores enriquecidos no campo escolhido na plataforma.

### Loja {#verify-storefront}

Procure o SKU na sua loja e abra a página de detalhes do produto. Confirme se o nome e a descrição correspondem ao enriquecimento aprovado. Verifique também os canais downstream que usam os mesmos campos de catálogo.

## Reverter um enriquecimento {#rollback}

Reverter o enriquecimento em [!DNL Adobe Brand Visibility].

- **[!DNL Adobe Commerce Optimizer]e terceiros:** [!DNL Adobe Commerce Optimizer] remove o valor da camada, portanto, a exibição do catálogo retorna o valor base original. Para uma plataforma de terceiros, sua integração sync-back grava o valor original de volta. Consulte [Reversão de identificador](../connect-to-abv/third-party/sync-back.md#handle-rollback).
- **[!DNL Adobe Commerce]na infraestrutura de nuvem ou no local, ou [!DNL Adobe Commerce as a Cloud Service]:** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## Substituições e assimilação do catálogo {#overrides-ingestion}

Para um catálogo [!DNL Adobe Commerce], outros processos, como chamadas REST API, importações de CSV, feeds PIM e edições manuais no Administrador, podem atualizar os mesmos campos de produto que [!DNL Adobe Brand Visibility].

| O que acontece | Resultado |
| --- | --- |
| Um processo externo envia o valor que existia **antes** da implantação | O valor implantado por meio de [!DNL Adobe Brand Visibility] permanece em vigor. A oportunidade não é revertida automaticamente. |
| Um processo externo envia um valor **novo** | [!DNL Adobe Commerce] aceita o novo valor. [!DNL Adobe Brand Visibility] normalmente marca a oportunidade como **[!UICONTROL Stale]**. |
| Alguém edita o valor manualmente no Administrador | O valor Admin tem prioridade. [!DNL Adobe Brand Visibility] marca a oportunidade como **[!UICONTROL Stale]**. Quando a análise for executada novamente, você poderá recalcular a oportunidade ou aceitar uma nova sugestão. |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## Práticas recomendadas {#best-practices}

- Documente qual sistema possui nomes de produtos e descrições para evitar conflitos com tarefas de PIM ou feed.
- Coordene implantações em massa com equipes de SEO e marca.
- Sincronizar novamente ou analisar novamente após importações de catálogo principal para que as oportunidades reflitam o catálogo atual.

## Experimente na demonstração {#demo}

Consulte a oportunidade de enriquecimento do catálogo de produtos no [ambiente de demonstração Frescopa](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3).

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->
