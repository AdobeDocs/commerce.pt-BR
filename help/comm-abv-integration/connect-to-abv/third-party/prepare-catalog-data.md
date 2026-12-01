---
title: Preparar os dados do catálogo
description: Planeje como mapear dados de produtos de terceiros para o catálogo [!DNL Adobe Commerce Optimizer] para que [!DNL Adobe Brand Visibility] possa gerar enriquecimento de alta qualidade.
role: Developer, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 3%
---
# Preparar os dados do catálogo

[!DNL Adobe Brand Visibility] pode usar somente os dados enviados. Um catálogo completo no [!DNL Adobe Commerce Optimizer] produz um melhor enriquecimento e ajuda os agentes de IA a fazer a correspondência entre os produtos e as solicitações dos compradores. Envie a quantidade de dados do produto que você tiver, não apenas os campos obrigatórios.

## Mapear três tipos de informações do produto {#map-information}

Os agentes de IA procuram três tipos de informações do produto. Planeje seu mapeamento para cobrir cada:

| Tipo | O que ele cobre | Exemplos | [!DNL Adobe Commerce Optimizer] campos |
| --- | --- | --- | --- |
| Núcleo | Fatos básicos | Nome, preço, disponibilidade, descrição, marca, categoria | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| Significado e intenção | Como é o produto e para quem ele serve | Público, material, cor, ajuste, cuidado, compatibilidade, casos de uso | `attributes` (um por característica), `description` |
| Relações | Relação entre produtos | Variantes, produtos similares, acessórios, pacotes | `configurations`, `links`, `bundles` |

Comece com uma localidade e um conjunto limitado de produtos em uma sandbox [!DNL Adobe Commerce Optimizer] e expanda.

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## Como [!DNL Adobe Commerce Optimizer] organiza os dados do catálogo {#how-aco-organizes-data}

- Todos os dados de produtos e preços são armazenados em um catálogo base.
- Cada produto é enviado uma vez por origem de catálogo, identificado por `source.locale`, como `en-US`. Se você vender em vários idiomas, envie uma versão de cada produto por localidade.
- Antes de enviar produtos, defina os atributos para cada local, incluindo o código, rótulo, tipo de dados e comportamento de pesquisa e listagem.
- Categorias, catálogos de preços e preços são enviados separadamente dos produtos.
- As políticas e exibições de catálogo, criadas na interface do usuário [!DNL Adobe Commerce Optimizer], controlam qual origem de catálogo, camadas e subconjuntos de dados são retornados quando o catálogo é lido.
- A assimilação é assíncrona. A API aceita sua solicitação (`{"status": "ACCEPTED", "acceptedCount": n}`) e a processa em segundo plano. Use a página [!UICONTROL Data Sync] para confirmar que os dados chegaram.

>[!IMPORTANT]
>
>Enviar entidades neste pedido: metadados de atributo, categorias, produtos, catálogos de preços e preços. Atributos e categorias de referência de produtos. Preços dos catálogos de preços de referência.

Para obter detalhes, consulte a [[!DNL Adobe Commerce Optimizer] documentação da API de assimilação de dados](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api).

## Próxima etapa {#next-step}

[Etapa 1: Assimilar o catálogo](ingest-catalog.md)
