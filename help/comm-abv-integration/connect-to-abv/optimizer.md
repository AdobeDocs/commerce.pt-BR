---
title: Conectar um Catálogo do [!DNL Adobe Commerce Optimizer] ao [!DNL Adobe Brand Visibility]
description: Conectar um catálogo Adobe Commerce Optimizer, incluindo aquele que contém um catálogo comercial de terceiros, a [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 0%
---
# Conectar um catálogo [!DNL Adobe Commerce Optimizer] a [!DNL Adobe Brand Visibility]

Adicione um modo de exibição de loja no [!DNL Adobe Brand Visibility] e, em seguida, trabalhe com seu Gerente Técnico de Conta para conectar seu locatário do [!DNL Adobe Commerce Optimizer]. O enriquecimento do catálogo aprovado está armazenado em [!DNL Adobe Commerce Optimizer] como uma camada chamada [!DNL Adobe Brand Visibility]. Seu catálogo base não foi alterado.

>[!IMPORTANT]
>
>Se o catálogo for proveniente de uma plataforma comercial de terceiros, esta será a etapa final da [configuração de terceiros](third-party/overview.md#implementation-lifecycle). Concluir [Etapa 1: Assimilar o catálogo](third-party/ingest-catalog.md) e [Etapa 2: Sincronizar dados enriquecidos](third-party/sync-back.md) primeiro.

## Antes de começar {#before-you-begin}

- Conclua os [pré-requisitos](../prerequisites.md).
- Confirme se o catálogo está disponível e sincronizado em [!DNL Adobe Commerce Optimizer].
- Tenha sua ID de locatário, região e tipo de ambiente do [!DNL Adobe Commerce Optimizer] (sandbox ou produção) de [!DNL Commerce Cloud Manager].

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## Adicionar uma exibição de loja {#add-store-view}

1. Em [!DNL Adobe Brand Visibility], no painel esquerdo, vá para **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Encontre a marca que deseja configurar e clique no ícone de lápis correspondente.

   ![Cartão de marca no Gerenciamento de marcas com o ícone de edição de lápis destacado](../assets/brand-management-edit-icon.png)

1. Clique em **[!UICONTROL Manage connections]**.
1. Selecione a guia **[!UICONTROL Commerce]** e clique em **[!UICONTROL Add Store View]**.

   ![Formulário de configuração do Commerce](../assets/abv-commerce-config.png)

1. Preencha os campos. Consulte [Descrições do campo](#field-descriptions).
1. Clique em **[!UICONTROL Save]**.

Para remover uma configuração de exibição de repositório, abra a entrada e clique em **[!UICONTROL Delete]**.

## Conectar seu locatário {#connect-tenant}

1. Trabalhe com seu Gerente técnico de conta para conectar o catálogo [!DNL Adobe Commerce Optimizer] ao seu locatário [!DNL Adobe Brand Visibility].
1. Aguarde a conclusão do trabalho de sincronização ou validação inicial antes de confiar nos resultados do catálogo ou da auditoria para a exibição da loja.
1. Verifique se os dados de catálogo e vitrine estão disponíveis em [!DNL Adobe Brand Visibility].

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## Descrições dos campos {#field-descriptions}

| Campo | Obrigatório | Descrição |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Sim | URL de vitrine para a exibição de loja, incluindo qualquer localidade ou prefixo de caminho, como `https://brand.example.com/` ou `https://brand.example.com/fr/`. [!DNL Adobe Brand Visibility] trata esta URL como um escopo para fluxos de trabalho de catálogo e auditoria. |
| [!UICONTROL Environment ID] | Sim | Identifica o ambiente [!DNL Adobe Commerce Optimizer] ao qual [!DNL Adobe Brand Visibility] se conecta. |
| [!UICONTROL Limit maximum characters for product name] | Não | Contagem máxima de caracteres para sugestões de nome de produto geradas. |
| [!UICONTROL Limit maximum characters for product description] | Não | Contagem máxima de caracteres para sugestões de descrição de produto geradas. |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## Próxima etapa {#next-steps}

[Revise as oportunidades de enriquecimento](../enrich-products/overview.md).
