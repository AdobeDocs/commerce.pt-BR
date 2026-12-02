---
title: 'Etapa 1: Assimilar o catálogo'
description: Crie ou implante um aplicativo de assimilação que envie um catálogo de comércio de terceiros para [!DNL Adobe Commerce Optimizer] e, em seguida, crie uma exibição de catálogo.
role: Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# Etapa 1: Assimilar o catálogo

Crie ou implante um aplicativo de assimilação no [!DNL Adobe App Builder] que leia os dados do produto da sua plataforma e os envie para [!DNL Adobe Commerce Optimizer]. Em seguida, crie uma exibição de catálogo que [!DNL Adobe Brand Visibility] e seu aplicativo de sincronização usam para ler o catálogo.

Antes de começar, [prepare seus dados de catálogo](prepare-catalog-data.md).

![Padrão de aplicativo de assimilação de catálogo](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## Escolha sua abordagem {#choose-approach}

| Sua plataforma | Abordagem |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | Use o Kit Inicial SFCC [!DNL Adobe Commerce Optimizer] ([Github](https://github.com/adobe-commerce/aco-sfcc-starter-kit)) e o cartucho SFCC [!DNL Adobe Commerce Optimizer] ([Github](https://github.com/adobe-commerce/aco-sfcc-cartridges)), ambos disponíveis no GitHub. |
| [!DNL SAP Commerce] | Um conector pré-construído está planejado para o início de dezembro de 2026. |
| Qualquer outra plataforma | Crie seu próprio aplicativo de assimilação no App Builder com o SDK [!DNL Adobe Commerce Optimizer]. Use o Starter Kit SFCC como referência. |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## Criar um aplicativo de assimilação {#build-ingestion-app}

1. **Configurar o SDK.** Use o TypeScript SDK (`@adobe-commerce/aco-ts-sdk`) ou o Java SDK. Configure o cliente com sua credencial, ID do locatário, região e ambiente. O SDK fornece métodos de criação, atualização e exclusão para produtos, metadados de produtos, categorias, catálogos de preços e preços.
1. **Mapear seus dados.** Mapeie dados da plataforma para o esquema [!DNL Adobe Commerce Optimizer], incluindo campos, atributos personalizados, funções de imagem, variantes e `variantReferenceId`, rotas de categoria e localidades. Mantenha o mapeamento em um local do código para facilitar a atualização.
1. **Enviar entidades em ordem:** metadados de atributo, categorias, produtos, catálogos de preços e preços.
1. **Implementar modos de sincronização.** A maioria dos aplicativos de assimilação fornece três:

   | Modo | Use-o para |
   | --- | --- |
   | Sincronização completa | Carregue o catálogo inteiro na primeira vez ou recrie-o. |
   | Sincronização delta | Enviar somente o que foi alterado desde a última execução. Agende-o com um acionador de alarme da App Builder, correspondente à frequência com que seu catálogo muda. A referência do Salesforce é executada de hora em hora, 15 minutos depois da hora. |
   | Sincronização sob demanda | Envie uma lista específica de SKUs para testes e correções. |

1. **Detectar alterações para sincronização delta.** Use carimbos de data e hora modificados por último, um trabalho de controle de alterações, um arquivo de exportação ou webhooks. A referência do Salesforce usa um cartucho que rastreia objetos alterados e os expõe por meio de uma API personalizada.

## Verificar assimilação {#verify-ingestion}

1. Em [!DNL Adobe Commerce Optimizer], vá para **[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**.
1. Selecione a origem do catálogo (localidade) que você enviou.
1. Verifique o número total de produtos e os produtos recebidos recentemente.
1. Procure por um SKU e abra seus dados JSON para confirmar se os campos e atributos chegaram como esperado.

## Criar uma exibição de catálogo {#create-catalog-view}

Na interface de usuário do [!DNL Adobe Commerce Optimizer], crie uma exibição de catálogo para a origem de catálogo enviada. Inclua a camada [!DNL Adobe Brand Visibility] para que a leitura de um produto no modo de exibição retorne o nome e a descrição enriquecidos.

Observe a ID de exibição do catálogo. Você precisa delas nas Etapas 2 e 3.

## Próxima etapa {#next-step}

[Etapa 2: sincronizar os dados enriquecidos novamente](sync-back.md)
