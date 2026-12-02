---
title: Limites e limites
description: Saiba o que a integração do [!DNL Adobe Brand Visibility] automatiza para cada fonte de catálogo, onde sua equipe permanece responsável e o que limita a cobertura.
role: Admin, User, Leader
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 1%
---
# Limites e limites

Use esta página para entender o que a integração do [!DNL Adobe Brand Visibility] automatiza e onde sua equipe permanece responsável.

## O que o Adobe faz ou não muda {#responsibilities}

| Origem do catálogo | Alças do Adobe | A sua equipe lida com |
| --- | --- | --- |
| [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local, ou [!DNL Adobe Commerce as a Cloud Service] | Aplica enriquecimento de catálogo aprovado a campos de produto. | Resolvendo conflitos com outros processos de assimilação. Consulte [Substituições e assimilação do catálogo](enrich-products/enrich-product-catalog.md#overrides-ingestion). |
| [!DNL Adobe Commerce Optimizer] | Armazena o enriquecimento do catálogo aprovado como uma camada. O catálogo base permanece inalterado. | Configurando exibições de catálogo que incluem a camada [!DNL Adobe Brand Visibility]. |
| Plataforma de comércio de terceiros | Armazena o enriquecimento do catálogo aprovado em [!DNL Adobe Commerce Optimizer] e emite eventos de atualização. O Adobe nunca grava diretamente em sua plataforma. | Assimilar o catálogo no [!DNL Adobe Commerce Optimizer] e compilando a integração sync-back que decide o que é gravado, quando e para quais campos. |

Para cada fonte, o enriquecimento de PDP é fornecido apenas aos agentes de IA na borda da CDN e não altera o catálogo, o código da loja ou o back-end de comércio.

## Rastree e legibilidade de bot {#crawling}

Os insights de catálogo e PDP pressupõem que os bots relevantes para LLM possam acessar os URLs importantes para você e que as páginas sejam estruturadas de modo que a análise automatizada seja confiável. Esses fatores podem reduzir a cobertura:

- Regras de robôs que bloqueiam rastreadores de IA
- Autenticação ou murais de login
- Bloqueio geográfico
- Personalização pesada

## Escala {#scale-limits}

Catálogos grandes e contagens altas de URL podem sobrecarregar a rastrea, a análise e a implantação de borda.

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## Tópicos relacionados {#related-topics}

- [Visão geral da integração](overview.md)
- [Pré-requisitos](prerequisites.md)
- [Visão geral do enriquecimento](enrich-products/overview.md)
