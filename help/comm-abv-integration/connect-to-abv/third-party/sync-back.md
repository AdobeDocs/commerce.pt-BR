---
title: 'Etapa 2: sincronizar dados enriquecidos de volta'
description: Crie um aplicativo de sincronização que acompanhe eventos de catálogo do [!DNL Adobe Commerce Optimizer] e grave nomes e descrições de produtos enriquecidos em sua plataforma de terceiros.
role: Developer
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 0%
---
# Etapa 2: sincronizar os dados enriquecidos novamente

Quando você aprova o enriquecimento do catálogo em [!DNL Adobe Brand Visibility], ele é gravado em [!DNL Adobe Commerce Optimizer] em uma camada denominada [!DNL Adobe Brand Visibility]. Seu catálogo base não foi alterado. Um aplicativo de sync-back, uma ação [!DNL Adobe I/O Runtime] no [!DNL Adobe App Builder], escuta eventos de catálogo, lê o produto enriquecido e grava campos alterados na sua plataforma.

![Padrão de aplicativo de sincronização de catálogo](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## Decidir para onde vão os dados enriquecidos {#decide-destination}

Responda a estas perguntas antes de criar:

| Pergunta | Por que é importante |
| --- | --- |
| Qual campo recebe a descrição enriquecida? | Muitas plataformas têm descrições curtas, longas e meta. Escolha o campo que a vitrine eletrônica exibe na página do produto. |
| Como as localidades são armazenadas e uma atualização as substitui ou mescla? | Determina se você deve enviar de volta todas as localidades em cada gravação. |

## Criar o aplicativo sync-back {#build-sync-back-app}

1. **Assinar eventos de catálogo.** No projeto [!DNL Adobe Developer Console], no mesmo espaço de trabalho de sua Ação em tempo de execução, adicione um registro de evento:

   - Provedor de eventos: `Commerce SaaS Catalog Events`
   - Evento: `Product Events ACO/CCDM` (`com.adobe.commerce.storefront.events.product.ccdm`)
   - Método de delivery: ação em tempo de execução que aponta para a ação de sincronização de retorno

   O evento é apenas uma notificação. Ela identifica o SKU, a origem do catálogo e o tipo de alteração, mas não contém conteúdo do produto.

1. **Filtrar eventos.** O feed cobre todas as alterações de produto no seu locatário, não apenas o enriquecimento. Processe um evento somente quando `instanceId` corresponder à ID do locatário e a camada for [!DNL Adobe Brand Visibility]. Ignore todos os outros.

1. **Leia o produto enriquecido.** Consulte a API do GraphQL de merchandising [!DNL Adobe Commerce Optimizer] por meio da exibição do catálogo. O cabeçalho `AC-View-ID` seleciona a exibição, que determina a localidade e as camadas retornadas:

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>
   
   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **Mapear, comparar e gravar.**

   - Mapeie a localidade e os campos [!DNL Adobe Commerce Optimizer] para a localidade e os campos da plataforma escolhidos.
   - Leia os valores atuais na sua plataforma. Grave somente campos diferentes. Se nada diferir, nada será feito.
   - Grave somente o local afetado. Se a API da sua plataforma substituir um campo localizado inteiro na atualização, envie de volta todos os outros valores de localidade inalterados para que eles não sejam excluídos.
   - Evite ou formate o texto como a plataforma espera, como HTML em campos de descrição.

## Reversão de identificador {#handle-rollback}

Quando você reverte o enriquecimento em [!DNL Adobe Brand Visibility], o [!DNL Adobe Commerce Optimizer] remove a camada e envia um evento de exclusão. Trate-o como uma atualização: leia o produto pela exibição de catálogo novamente, que agora retorna seus valores base originais, e escreva esses valores de volta.

## Próxima etapa {#next-step}

[Etapa 3: Conectar [!DNL Adobe Commerce Optimizer] a [!DNL Adobe Brand Visibility]](../optimizer.md)
