---
title: Preparar a página de logon da loja Luma
description: Permitir que os compradores entrem para agentes de IA em uma loja Luma com uma página de entrada [!DNL Adobe Commerce] e tela de consentimento.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 0%
---

# Configurar logon para uma loja Luma

[!BADGE Somente PaaS]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."}

Em uma loja Luma, o comprador entra em uma página [!DNL Adobe Commerce], portanto, o logon usa a sessão de cliente [!DNL Adobe Commerce]:

1. Nas [configurações da loja](../authentication.md#storefront-settings), mantenha a **[!UICONTROL Sign-in URL]** sugerida, a página de logon nativa (`customer/account/login`) ou insira outra página de entrada da sua loja Luma. A página deve conectar o comprador à sessão de cliente [!DNL Adobe Commerce].

1. Após o logon, o comprador retorna à solicitação de autorização e aprova o acesso solicitado em uma tela de consentimento. A tela de consentimento não é exibida novamente para escopos que o comprador já aprovou para o cliente.

## Próxima etapa {#next-step}

Retorne a [Configurar a autenticação do comprador](../authentication.md#activate) e ativar o MCP do Comprador.
