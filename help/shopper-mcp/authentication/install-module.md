---
title: Instale o Módulo de habilitação de autenticação MCP do consumidor
description: Instale o módulo de habilitação de Autenticação MCP do Shopper em [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local para adicionar o servidor OAuth 2.0 e registrar seu armazenamento no Servidor MCP do Shopper.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 4f38353c1d4b900f6452dfe57aba87e0d719965b
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 0%
---

# Instale o módulo de habilitação de Autenticação MCP do Comprador

[!BADGE Somente PaaS]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."}

O módulo de habilitação de Autenticação MCP do Comprador adiciona o servidor OAuth 2.0 do [!DNL Adobe Commerce] que permite que os compradores entrem de um agente de IA e registrem seu armazenamento no Servidor MCP do Comprador. É a primeira etapa em [configurar a autenticação do comprador](../authentication.md).

## Quando você precisar desse módulo {#when-needed}

| Você deseja que os agentes | Módulo necessário? |
| --- | --- |
| Pesquisar, navegar e comparar produtos | Não |
| Gerenciar um carrinho de convidados | Não |
| Ler ou atualizar o carrinho, os pedidos, os endereços, o perfil ou a lista de desejos de um comprador conectado | Sim, em [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local |

O módulo não fornece dados de catálogo. Consulte [Pré-requisitos](../prerequisites.md#catalog-data).

O [!DNL Adobe Commerce as a Cloud Service] inclui esses recursos, portanto, não é necessário instalar o módulo lá.

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## Antes de começar {#before-you-begin}

- Conclua os [pré-requisitos](../prerequisites.md).
- Configure as chaves de API do Commerce Services Connector para o ambiente de produção ou sandbox que você deseja conectar. Consulte [Commerce Services Connector](https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/integration-services/saas).

## Instalar o módulo {#install}

1. Adicione o módulo. Ele também instala o servidor [!DNL Adobe Commerce] OAuth 2.0 (`adobe-commerce/module-oauth2-server`):

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. No modo de produção, compile o código e implante conteúdo estático.

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

O servidor OAuth 2.0 fica ativo assim que o módulo é instalado.

## Próxima etapa {#next-step}

[Configurar autenticação do comprador](../authentication.md)
