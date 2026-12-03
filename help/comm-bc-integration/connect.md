---
title: Conectar [!DNL Adobe Brand Concierge] ao Commerce
description: Conecte o [!DNL Adobe Brand Concierge] ao seu armazenamento [!DNL Adobe Commerce] na interface do compositor, revise as habilidades pré-configuradas do Commerce e teste os resultados na visualização.
role: Admin, Developer
feature: Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# Conectar [!DNL Adobe Brand Concierge] ao Commerce

Conecte [!DNL Adobe Brand Concierge] ao Servidor MCP do Comprador [!DNL Adobe Commerce] na interface do usuário do compositor [!DNL Adobe Brand Concierge]. Em seguida, analise as habilidades do Commerce e teste-as na pré-visualização.

>[!IMPORTANT]
>
>Na interface do compositor [!DNL Adobe Brand Concierge], você pode configurar a conexão somente para [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local. Para projetos do Commerce que usam o [!DNL Adobe Commerce as a Cloud Service] ou o [!DNL Adobe Commerce Optimizer], entre em contato com o gerente de conta do [!DNL Adobe Commerce] e a equipe de implementação do Adobe para solicitar configuração.

## Pré-requisitos {#prerequisites}

- Sua organização está provisionada para [!DNL Adobe Brand Concierge]. Para obter acesso, entre em contato com a equipe de conta da Adobe. Consulte a [[!DNL Adobe Brand Concierge] documentação](https://experienceleague.adobe.com/pt-br/docs/brand-concierge/content/home){target="_blank"}.
- Sua implantação do Commerce tem o [!DNL Catalog Service] e o [!DNL Live Search] configurados e atende aos [pré-requisitos de servidor MCP do consumidor](/help/shopper-mcp/prerequisites.md) restantes.
- Você tem a ID do ambiente e a chave pública da API do Commerce Services Connector para o ambiente Commerce que deseja conectar. Um administrador do Commerce pode fornecer ambos. Consulte [Identificar seu ambiente](/help/shopper-mcp/connect.md#identify-environment).

## Escolha o caminho de configuração {#deployment}

O caminho de configuração depende de onde o projeto do Adobe Commerce é implantado:

- **[!DNL Adobe Commerce]na infraestrutura de nuvem ou no local:** Continue para [Conectar-se ao Servidor MCP do Shopper](#connect).
- **[!DNL Adobe Commerce as a Cloud Service]ou [!DNL Adobe Commerce Optimizer]:** Contate o gerente de conta do [!DNL Adobe Commerce] para solicitar a configuração de conexão.  Após a conexão ser configurada, continue para [Analisar as habilidades do Commerce](#review-skills).

## Conectar-se ao Servidor MCP do Comprador {#connect}

1. Na interface do compositor [!DNL Adobe Brand Concierge], abra **[!UICONTROL Browse integrations]**.

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. Clique no cartão **[!UICONTROL Commerce MCP]**.

   O painel de configuração **[!UICONTROL Commerce MCP]** é aberto.

   ![Painel de configuração do Commerce MCP na página Procurar integrações da interface do compositor](assets/cfg-comm-bc.png){width="600" zoomable="yes"}

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. Preencha os campos e clique em **[!UICONTROL Done]**. Consulte [Campos de conexão](#fields).

### Campos de conexão {#fields}

| Campo | Obrigatório | Descrição |
| --- | --- | --- |
| [!UICONTROL Instance name] | Sim | Um nome que identifica esta conexão Commerce em [!DNL Adobe Brand Concierge], como `Commerce MCP`. |
| [!UICONTROL Environment ID] | Sim | A ID de ambiente do Commerce. Depois de inseri-lo, clique em **[!UICONTROL Fetch details]** para carregar as opções de exibição de site, loja e loja. |
| [!UICONTROL Website code] | Sim | O site a ser conectado. Select na lista. |
| [!UICONTROL Store code] | Sim | O armazenamento a ser conectado. Select na lista. |
| [!UICONTROL Store view code] | Sim | A exibição de loja a ser conectada. Ele determina o local e os dados relacionados que os compradores veem. Select na lista. |
| [!UICONTROL API key] | Sim | A chave pública da API do Commerce Services Connector para o mesmo ambiente. Não insira a chave privada. |
| [!UICONTROL Magento endpoint] | Não | A URL do Commerce GraphQL, normalmente a URL de base de armazenamento mais `/graphql`. |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## Revise as habilidades do Commerce {#review-skills}

Após se conectar, [!DNL Adobe Brand Concierge] adiciona as duas habilidades do Commerce. Ambos são pré-configurados a partir de modelos, portanto, na maioria dos casos, você só precisa revisar e aceitar cada habilidade.

![Cartões de habilidades de Descoberta de Catálogo da Adobe Commerce e Comparação de Produtos da Adobe Commerce na página de habilidades de Navegação](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### Revise a habilidade Descoberta de catálogo {#catalog-discovery}

1. Na página **[!UICONTROL Browse skills]**, clique em **[!UICONTROL Adobe Commerce Catalog Discovery]**.
1. Revise a descrição e as instruções da habilidade e edite-as se sua experiência precisar de um comportamento diferente.
1. Aceite a configuração.

### Revisar a habilidade para comparação de produtos {#product-comparison}

1. Na página **[!UICONTROL Browse skills]**, clique em **[!UICONTROL Adobe Commerce Product Comparison]**.
1. Revise a descrição e as instruções da habilidade e edite-as se sua experiência precisar de um comportamento diferente.
1. Aceite a configuração.

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## Testar a integração {#test}

Use a visualização para confirmar se o [!DNL Adobe Brand Concierge] retorna os produtos certos do catálogo.

1. Abra a visualização.
1. Insira uma pergunta de produto, como `Show me running shoes under $100`.
1. Confirme se os produtos retornados existem na exibição de loja conectada e se seus nomes e preços estão corretos.

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

Se a pesquisa não retornar resultados, confirme se [!DNL Live Search] está habilitado e se os dados do catálogo estão disponíveis. Se os resultados mostrarem produtos errados ou dados da loja, verifique a ID do ambiente e os códigos de exibição do site, da loja e da loja. Para obter mais verificações, consulte [Conexão e ferramentas](/help/shopper-mcp/troubleshooting.md#connection).

## Tópicos relacionados {#related}

- [Visão geral da integração do [!DNL Adobe Brand Concierge]](overview.md)
- [Visão geral do servidor MCP do consumidor](/help/shopper-mcp/overview.md)
- [Documentação do [!DNL Adobe Brand Concierge]](https://experienceleague.adobe.com/pt-br/docs/brand-concierge/content/home)
