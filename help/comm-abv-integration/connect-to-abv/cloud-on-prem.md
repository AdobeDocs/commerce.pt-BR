---
title: Conectar um Catálogo do [!DNL Adobe Commerce] ao [!DNL Adobe Brand Visibility]
description: Conecte um catálogo do Adobe Commerce na infraestrutura em nuvem, no local ou no Adobe Commerce as a Cloud Service a [!DNL Adobe Brand Visibility] antes de revisar oportunidades.
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '251'
ht-degree: 0%
---
# Conectar um catálogo [!DNL Adobe Commerce] a [!DNL Adobe Brand Visibility]

Configure uma conexão de exibição de repositório para que [!DNL Adobe Brand Visibility] possa acessar seu catálogo [!DNL Adobe Commerce]. O enriquecimento do catálogo aprovado é aplicado aos campos de produto neste catálogo.

Essas etapas são as mesmas para [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local e para [!DNL Adobe Commerce as a Cloud Service].

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## Antes de começar {#before-you-begin}

Conclua os [pré-requisitos](../prerequisites.md) e obtenha o seguinte do administrador do Commerce:

- URL de exibição da loja
- ID do ambiente
- Código do site, código da loja e código de visualização da loja
- Chave de API
- Nome do host e ponto de extremidade [!DNL Adobe Commerce], se o ambiente exigir

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## Adicionar uma exibição de loja {#add-store-view}

1. Em [!DNL Adobe Brand Visibility], no painel esquerdo, vá para **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Encontre a marca que deseja configurar e clique no ícone de lápis correspondente.

   ![Cartão de marca no Gerenciamento de marcas com o ícone de edição de lápis destacado](../assets/brand-management-edit-icon.png)

1. Clique em **[!UICONTROL Manage connections]**.
1. Selecione a guia **[!UICONTROL Commerce]** e clique em **[!UICONTROL Add Store View]**.

   ![Formulário de configuração do Commerce com os campos URL de Exibição de Armazenamento, ID do Ambiente, Código do Site, Código de Armazenamento e Código de Exibição de Armazenamento obrigatórios](../assets/abv-commerce-paas-config.png)

1. Preencha os campos. Consulte [Descrições do campo](#commerce-connection-fields).
1. Clique em **[!UICONTROL Save]**.

Para remover uma configuração de exibição de repositório, abra a entrada e clique em **[!UICONTROL Delete]**.

## Descrições dos campos {#commerce-connection-fields}

| Campo | Obrigatório | Descrição |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Sim | URL de vitrine para a exibição de loja, incluindo qualquer localidade ou prefixo de caminho, como `https://brand.example.com/fr/`. |
| [!UICONTROL Environment ID] | Sim | Identifica o ambiente [!DNL Adobe Commerce] ao qual [!DNL Adobe Brand Visibility] se conecta. |
| [!UICONTROL Website Code] | Sim | Código do site [!DNL Adobe Commerce]. |
| [!UICONTROL Store Code] | Sim | Código para o armazenamento [!DNL Adobe Commerce]. |
| [!UICONTROL Store View Code] | Sim | Código para a exibição de armazenamento [!DNL Adobe Commerce]. |
| [!UICONTROL Host Name] | Não | Nome do host da instância [!DNL Adobe Commerce]. |
| [!UICONTROL Adobe Commerce Endpoint] | Não | URL da instância [!DNL Adobe Commerce]. |
| [!UICONTROL API Key] | Sim | Autentica solicitações para [!DNL Adobe Commerce] APIs. Clique em **[!UICONTROL Copy]** para copiar a chave salva. |

## Próxima etapa {#next-steps}

[Revise as oportunidades de enriquecimento](../enrich-products/overview.md).
