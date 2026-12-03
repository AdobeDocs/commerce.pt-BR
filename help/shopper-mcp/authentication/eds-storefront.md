---
title: Preparar a página de logon da Commerce Storefront
description: Adicione a entrega OAuth 2.0 para agentes de IA aos blocos de entrada e criação-conta da Commerce Storefront fornecidos por [!DNL Edge Delivery Services].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 0%
---

# Preparar a página de logon da Commerce Storefront

A página de logon é para onde o agente envia o comprador. A página recebe os parâmetros de solicitação do OAuth 2.0 (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) em sua cadeia de caracteres de consulta.

Na Commerce Storefront habilitada por [!DNL Edge Delivery Services], a entrega do OAuth 2.0 é executada nos blocos `commerce-login` e `commerce-create-account`. Se sua loja foi criada no [modelo do Commerce](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491), siga [Entrar ou crie uma conta para os agentes de IA com OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/) para atualizar esses blocos.

## Próxima etapa {#next-step}

Retorne a [Configurar a autenticação do comprador](../authentication.md#activate) e ativar o MCP do Comprador.
