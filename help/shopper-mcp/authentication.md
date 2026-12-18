---
title: Configurar a autenticação do consumidor
description: Permitir que os compradores entrem na conta [!DNL Adobe Commerce] de um agente de IA para que o Servidor MCP do Comprador possa gerenciar o carrinho, os pedidos e o perfil em nome deles.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1591'
ht-degree: 3%
---

# Configurar autenticação do comprador

A autenticação do comprador permite que um comprador entre na conta [!DNL Adobe Commerce] de um agente de IA, para que o agente possa enviar solicitações ao Servidor MCP do consumidor como comprador conectado.

[!DNL Adobe Commerce] atua como servidor de autorização OAuth 2.0. O comprador sempre faz logon na loja, para que o agente nunca veja a senha do comprador:

1. O agente envia o comprador para a página de logon da loja.
1. O comprador entra ou cria uma conta.
1. [!DNL Adobe Commerce] retorna um código de autorização único para o agente.
1. O agente troca o código por um token de acesso e um token de atualização.
1. O Servidor MCP do Comprador chama a API do GraphQL [!DNL Adobe Commerce] com o token de acesso. O token pode chamar somente as operações de GraphQL cobertas por seus escopos.

O fluxo usa a concessão de código de autorização OAuth 2.0 com PKCE (Chave de prova para troca de código). A descoberta de produtos não requer autenticação do comprador.

>[!NOTE]
>
>No [!DNL Adobe Commerce Optimizer], os compradores entram em seu próprio servidor de autorização OAuth 2.0 e somente suas ferramentas personalizadas recebem o token do comprador. Consulte [Configurar autenticação do comprador para o Adobe Commerce Optimizer](authentication/aco-merchant.md) e, para construtores de agentes, [Configurar um agente de IA para autenticação do comprador](authentication/aco-agent.md).

## Antes de começar {#before-you-begin}

- Verifique se a implantação atende aos [pré-requisitos](prerequisites.md).
- Certifique-se de que sua vitrine e sua instância do [!DNL Adobe Commerce] sejam servidas por HTTPS.
- [!BADGE Somente PaaS]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."} [Instale o módulo de habilitação de Autenticação MCP do Shopper](authentication/install-module.md).
- Certifique-se de que sua função de Administrador possa acessar as páginas MCP do consumidor. Funções com acesso a todos os recursos, como **[!UICONTROL Administrators]**, já têm acesso. As funções personalizadas não recebem os novos recursos automaticamente. Consulte [Permissões de administrador](#admin-permissions).

## Permissões de administrador {#admin-permissions}

O MCP do consumidor adiciona um recurso **[!UICONTROL Agentic Commerce]** no nível superior da árvore de recursos de função. Para conceder a uma função personalizada, vá para **[!UICONTROL System]** > _[!UICONTROL Permissions]_>**[!UICONTROL User Roles]**, abra a função e selecione os recursos na guia **[!UICONTROL Role Resources]**. Consulte [Funções do usuário](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/user-accounts/permissions-user-roles).

>[!NOTE]
>
>[!BADGE Somente SaaS]{type=Positive url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplicável somente a projetos do Adobe Commerce as a Cloud Service (infraestrutura SaaS gerenciada pela Adobe)."} Cada instância inclui funções padrão. **[!UICONTROL Administrators (Default)]** e **[!UICONTROL Integrations (Default)]** têm acesso a todos os recursos, incluindo **[!UICONTROL Agentic Commerce]**. **[!UICONTROL Developers (Default)]** e **[!UICONTROL Users (Default)]** não incluem os recursos **[!UICONTROL Agentic Commerce]**. Não é possível renomear ou excluir as funções padrão, mas você pode editar os recursos delas da mesma maneira. Antes de clicar em **[!UICONTROL Save Role]**, abra a guia **[!UICONTROL Role Info]** e clique em **[!UICONTROL Confirm Identity]** ao lado de **[!UICONTROL Verify Identity with Adobe IMS]**. A função não é salva até que sua identidade do Adobe seja verificada.

| Recurso | Concede acesso a | ID do recurso |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | A página **[!UICONTROL OAuth 2.0 Clients]** | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | A página **[!UICONTROL Shopper MCP]** e **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

Os recursos **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** e **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** mostram as seções MCP e OAuth2 do consumidor na página de configuração do Commerce, mas não concedem acesso à página em si. Para abrir a página de configuração (**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**), a função também precisa do recurso principal de mesmo nome. Select na árvore de recursos da função.

As alterações de função entrarão em vigor na próxima vez que um usuário fizer logon. Depois de alterar uma função, peça aos usuários com essa função para desconectarem-se e entrarem novamente.

As páginas estão em menus diferentes, dependendo da interface do usuário do administrador:

| Interface do administrador | Clientes do OAuth 2.0 | MCP do consumidor |
| --- | --- | --- |
| Interface do usuário do Unified Shell [!BADGE Somente SaaS]{type=Positive tooltip="Aplicável somente a projetos do Adobe Commerce as a Cloud Service e do Adobe Commerce Optimizer (infraestrutura SaaS gerenciada pela Adobe)."} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| Interface clássica | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## Etapa 1: Registrar um cliente OAuth 2.0 {#register-client}

Um cliente OAuth 2.0 identifica o aplicativo que solicita acesso ao comprador.

1. No Administrador do Commerce, abra a página **[!UICONTROL OAuth 2.0 Clients]**. Consulte [Permissões de administrador](#admin-permissions) para obter o caminho do menu.

1. Clique em **[!UICONTROL New Client]**.

1. Insira um **[!UICONTROL Name]**. Novos clientes estão ativos.

1. Em **[!UICONTROL Redirect URIs]**, insira um URI por linha. O URI de redirecionamento de cada solicitação deve corresponder exatamente a um desses valores.

   Cada URI deve ser absoluto e não ter nenhum fragmento (`#`). Use `https`, `http` em `localhost`, `127.0.0.1` ou `[::1]` para testes locais ou um esquema de uso privado, como `com.example.app:` para aplicativos nativos.

1. Em **[!UICONTROL Allowed Scopes]**, selecione os escopos que o cliente pode solicitar. Consulte [Escopos](#scopes).

1. Clique em **[!UICONTROL Save Client]**.

   ![Formulário do cliente OAuth 2.0](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. Copie o **[!UICONTROL Client ID]** e o segredo do cliente da mensagem de confirmação.

>[!WARNING]
>
>O segredo do cliente é exibido apenas uma vez. Armazene-o em um gerenciador de segredos. Nunca o coloque em código de vitrine, cabeçalhos de solicitação MCP ou controle de origem.

>[!IMPORTANT]
>
>Os compradores não precisam aprovar o cliente em uma tela de consentimento quando fazem logon por meio de uma loja headless. O registro de um cliente o aprova para cada comprador que faz logon. Registre apenas clientes confiáveis e conceda apenas os escopos necessários.

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### Escopos {#scopes}

| Escopo | Permite que o agente |
| --- | --- |
| `cart_read` | Leia o carrinho do comprador |
| `cart_write` | Adicionar, atualizar e remover itens do carrinho e fazer check-out |
| `customer_orders_read` | Ler as ordens do comprador |
| `customer_profile_read` | Leia as informações da conta do comprador |
| `customer_profile_write` | Atualize as informações da conta do comprador |
| `customer_addresses_read` | Leia os endereços do comprador |
| `customer_addresses_write` | Adicionar, atualizar e excluir os endereços do comprador |
| `wishlist_read` | Leia a lista de desejos do comprador |

Um token de acesso pode chamar somente as operações de GraphQL vinculadas aos seus escopos. Todas as outras operações são recusadas com um erro `graphql-authorization`. As consultas de catálogo, loja e CMS não precisam de um escopo.

## Etapa 2: definir as configurações de vitrine eletrônica {#storefront-settings}

O servidor MCP do consumidor recebe a URL da vitrine e as URLs de política para cada visualização de loja. O Commerce usa o URL de entrada para enviar os compradores para a página de entrada direita.

1. No Administrador do Commerce, vá para **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**.

1. Select a exibição de loja no seletor **[!UICONTROL Scope]**.

1. Expanda a seção **[!UICONTROL Storefront]** e revise os valores. Campos vazios mostram um valor sugerido.

   | Campo | Descrição |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | Home page da loja onde os compradores continuam seu carrinho. |
   | **[!UICONTROL Sign-in URL]** | Página da loja na qual os compradores fazem logon para vincular sua conta com um agente de IA. Consulte [Etapa 3](#sign-in-page). [!BADGE Somente PaaS]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."} O valor sugerido é a página de logon nativa (`customer/account/login`) ou `customer/login` quando o módulo CDN [!DNL Fastly] está configurado com uma ID de serviço e um token de API e o serviço [!DNL Fastly] é roteado para [!DNL Edge Delivery Services]. |
   | **[!UICONTROL Privacy Policy URL]** | Página de política de privacidade da loja. |
   | **[!UICONTROL Terms of Service URL]** | Página de Termos de serviço da loja. |

   Todos os valores devem ser absolutos `https` URLs.

   ![Configurações de vitrine de MCP do consumidor](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. Clique em **[!UICONTROL Save Config]**.

   Até que você salve, o URL da loja e o URL de entrada usarão os valores sugeridos. A política de privacidade e os URLs de termos de serviço são publicados somente após ser salvo.

## Etapa 3: preparar a página de logon {#sign-in-page}

A página de logon é para onde o agente envia o comprador. A página recebe os parâmetros de solicitação do OAuth 2.0 (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) em sua cadeia de caracteres de consulta.

Siga o guia da loja:

| Loja | Guia |
| --- | --- |
| Commerce Storefront ativado por [!DNL Edge Delivery Services] | [Preparar a página de entrada da Commerce Storefront](authentication/eds-storefront.md) |
| Outra loja headless | [Preparar uma página de entrada da loja headless](authentication/headless-storefront.md) |
| Loja Luma [!BADGE Somente PaaS]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."} | [Preparar a página de entrada da vitrine Luma](authentication/luma-storefront.md) |

### Rotear os caminhos do OAuth 2.0 em [!DNL Fastly] {#fastly}

[!BADGE Somente PaaS]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."}

Você pode definir o emissor do servidor de autorização em **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]**. Se você deixar o campo em branco, o servidor usará o URL de base seguro da exibição de armazenamento.

Se o [!DNL Fastly] atender sua loja [!DNL Edge Delivery Services] e o [!DNL Adobe Commerce] no mesmo domínio, configure o Fastly para rotear as solicitações dos seguintes caminhos para [!DNL Adobe Commerce]:

- `/oauth2ac/*`: ponto de extremidade de autorização
- `/rest/V1/oauth2ac/*`: token, revogação e pontos de extremidade de introspecção
- `/.well-known/oauth-authorization-server`: metadados do servidor de autorização
- `/.well-known/oauth2ac/jwks`: chaves de assinatura

Se [!DNL Adobe Commerce] for executado em um domínio diferente da loja, defina **[!UICONTROL Issuer]** para o domínio da loja e roteie os mesmos caminhos da CDN da loja para [!DNL Adobe Commerce]. Os metadados criam cada endpoint do emissor.

Mantenha os cabeçalhos de cache que [!DNL Adobe Commerce] envia: as respostas de token não são armazenáveis em cache, e os metadados e as chaves de assinatura são armazenáveis em cache por um curto período.

## Etapa 4: Ativar MCP do consumidor {#activate}

A Ativation registra sua loja com o servidor MCP do consumidor, para que os agentes de IA possam encontrar suas vitrines e entrar em seus compradores.

1. No Administrador do Commerce, abra a página **[!UICONTROL Shopper MCP]**. Consulte [Permissões de administrador](#admin-permissions) para obter o caminho do menu.

1. Clique em **[!UICONTROL Activate]**.

   **[!UICONTROL Status]** alterações feitas em **[!UICONTROL Active]**, e **[!UICONTROL Last published]** mostra a data e a hora da ativação. O **[!UICONTROL Registry entry]** lista os pontos de extremidade e as exibições de repositório publicados.

   ![Página MCP do consumidor](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

Para aplicar atualizações depois de adicionar ou alterar os modos de exibição de loja ou alterar as configurações de vitrine eletrônica, clique em **[!UICONTROL Republish]**.

Para desativar o MCP do consumidor, clique em **[!UICONTROL Deactivate]**.  A desativação não remove seu armazenamento do registro.

O ambiente do Commerce Services Connector determina o registro: as chaves de produção são publicadas na produção e as chaves de sandbox são publicadas na sandbox. Para os pontos de extremidade do Registro, consulte [Pontos de extremidade por região e ambiente](connect.md#endpoints).

## Etapa 5: verificar a configuração {#verify}

1. Abra os metadados do servidor de autorização e confirme se ele retorna `200` com seu emissor, pontos de extremidade e escopos:

   | Implantação | URL de metadados |
   | --- | --- |
   | [!DNL Adobe Commerce] na infraestrutura de nuvem ou somente no local [!BADGE PaaS]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."} | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service] [!BADGE Somente SaaS]{type=Positive url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplicável somente a projetos do Adobe Commerce as a Cloud Service (infraestrutura SaaS gerenciada pela Adobe)."} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. Confirme se a página MCP do consumidor mostra **[!UICONTROL Active]**.

1. Em um ambiente de não produção, conecte um agente de IA, peça que ele mostre seu carrinho e faça logon quando ele o enviar para a loja. Confirme se o agente retorna seu carrinho.

Os metadados listam os pontos de extremidade de token, revogação e introspecção, as chaves de assinatura (JWKS) e os métodos de autenticação de cliente com suporte (`client_secret_basic`, `client_secret_post`).

## Próxima etapa {#next-step}

[Conectar-se ao Servidor MCP do Comprador](connect.md)
