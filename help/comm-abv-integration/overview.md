---
title: Integrar catálogos Commerce com [!DNL Adobe Brand Visibility]
description: Saiba como conectar um catálogo de comércio do Adobe Commerce, do Adobe Commerce Optimizer ou de terceiros ao [!DNL Adobe Brand Visibility] ajuda os assistentes de IA a encontrar, entender e recomendar seus produtos.
role: Admin, User, Leader, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 1%
---
# Integrar catálogos de comércio com o [!DNL Adobe Brand Visibility]

O [!DNL Adobe Brand Visibility] é uma solução corporativa que ajuda as marcas a monitorar, analisar e otimizar como seu conteúdo aparece nas respostas de modelos de idiomas grandes (LLMs) e assistentes de IA. Como os compradores usam cada vez mais as ferramentas de IA para pesquisar e descobrir produtos, o [!DNL Adobe Brand Visibility] ajuda a garantir que sua marca e catálogo sejam citados com precisão e exibidos em contexto.

A conexão com um catálogo de comércio permite que [!DNL Adobe Brand Visibility] mude de insights de conteúdo amplos para **recomendações com reconhecimento de catálogo**. Você pode:

- **Identifique** lacunas e inconsistências nos dados de catálogo, como títulos, descrições e atributos estruturados, que afetam como os LLMs interpretam seus produtos.
- **Revisão** sugeriu melhorias com o contexto de suporte, incluindo justificativas e comparações antes e depois.
- **Implante** otimizações aprovadas para o catálogo e a loja e reverta-as quando necessário.

Seu catálogo continua sendo a fonte da verdade. Revise e aprove cada sugestão antes que ela entre em vigor.

>[!NOTE]
>
>Este guia aborda o lado do Commerce na integração. Para obter informações gerais sobre [!DNL Adobe Brand Visibility], consulte a [[!DNL Adobe Brand Visibility] documentação](https://experienceleague.adobe.com/pt-br/docs/brand-visibility/using/home).

## Quem é este guia {#who-this-is-for}

- **Comerciantes e comerciantes digitais** que desejam que os dados do produto sejam precisos e consistentes em respostas geradas por IA e precisam de uma maneira controlada para melhorar a cópia do catálogo em escala.
- **Administradores do Commerce** que são proprietários da integridade do catálogo, dos processos de Administração e das integrações (API, CSV, PIM) que alimentam os atributos do produto.
- **Desenvolvedores** que criam as integrações de assimilação e de retorno de sincronização necessárias para uma plataforma de comércio de terceiros.

## Tipos de enriquecimento {#enrichment-types}

A integração fornece dois tipos de otimização. Para obter detalhes, consulte a [Visão geral do enriquecimento](enrich-products/overview.md).

| | Enriquecimento do catálogo de produtos | Enriquecimento da página de detalhes do produto (PDP) |
| --- | --- | --- |
| O que muda | Nomes e descrições de produtos | Uma versão voltada para IA da página do produto com dados estruturados do produto |
| Quem vê | Todos, em todos os canais que usam seu catálogo | Somente agentes de IA. Os compradores não veem as alterações em suas páginas. |
| Como é entregue | Escrito no catálogo (consulte a tabela abaixo) | [Otimizar no Edge](https://experienceleague.adobe.com/pt-br/docs/brand-visibility/using/resources/optimize-at-edge/overview), na borda da rede de entrega de conteúdo (CDN) |

## Fontes de catálogo suportadas {#supported-sources}

A forma como o enriquecimento do **catálogo** aprovado chega ao seu catálogo depende de onde seu catálogo é gerenciado. O enriquecimento de PDP funciona da mesma forma para cada fonte.

| Origem do catálogo | Para onde vai o enriquecimento do catálogo aprovado | Guia de conexão |
| --- | --- | --- |
| [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local, ou [!DNL Adobe Commerce as a Cloud Service] | Aplicado aos campos de produto no catálogo [!DNL Adobe Commerce]. Os usuários administradores podem substituir os valores enriquecidos. | [Conectar um [!DNL Adobe Commerce] catálogo](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer] (incluindo headless) | Armazenado em [!DNL Adobe Commerce Optimizer] como uma camada de catálogo denominada [!DNL Adobe Brand Visibility]. O catálogo base permanece inalterado. | [Conectar um [!DNL Adobe Commerce Optimizer] catálogo](connect-to-abv/optimizer.md) |
| Plataforma de comércio de terceiros, como [!DNL Salesforce B2C Commerce] ou [!DNL SAP Commerce] | Armazenado em [!DNL Adobe Commerce Optimizer] como uma camada. Sua integração de sync-back recupera os valores e os grava na plataforma. | [Como a integração de terceiros funciona](connect-to-abv/third-party/overview.md) |

## Como os dados fluem {#data-flow}

![Visão geral da integração](./assets/abv-integration-overview.png)

| Direção | O que se move |
| --- | --- |
| **Catálogo externo para[!DNL Adobe Brand Visibility]** | Seu catálogo conectado fornece dados de produto e URL que [!DNL Adobe Brand Visibility] usa para gerar oportunidades e sugestões. |
| **[!DNL Adobe Brand Visibility]para catálogo e vitrine** | O enriquecimento do catálogo aprovado é gravado conforme descrito em [Fontes de catálogo com suporte](#supported-sources). O enriquecimento aprovado do PDP é entregue aos agentes de IA na loja por meio da opção Otimizar na Edge. |

## Introdução {#get-started}

1. Revise os [pré-requisitos](prerequisites.md).
1. [Escolha um caminho de conexão](connect-to-abv/overview.md) e conecte seu catálogo.
1. [Revise e implante oportunidades de enriquecimento](enrich-products/overview.md).

## Tópicos relacionados {#related-topics}

- [Limites e limites](boundaries-limits.md)
- [Notas de versão](release-notes.md)
