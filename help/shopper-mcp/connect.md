---
title: Conectar-se ao Servidor MCP do Comprador
description: Conecte um cliente MCP ao servidor MCP do consumidor identificando seu ambiente, definindo os cabeçalhos necessários, inicializando uma sessão e verificando as ferramentas.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '823'
ht-degree: 1%
---

# Conectar-se ao Servidor MCP do Comprador

Conecte seu cliente MCP ao ponto de acesso do servidor MCP do consumidor atribuído ao seu ambiente, envie os cabeçalhos necessários e verifique se as ferramentas e os dados de catálogo esperados são retornados.

## Antes de começar {#before-you-begin}

- Verifique se a implantação atende aos [pré-requisitos](prerequisites.md).
- Para ferramentas de carrinho, pedido e conta, [configure a autenticação do comprador](authentication.md). Em [!DNL Adobe Commerce Optimizer], [configure a autenticação do comprador para ferramentas personalizadas](authentication/aco-merchant.md).
- Use um cliente MCP compatível com HTTP POST e JSON-RPC 2.0.
- Comece em um ambiente de não produção.

## Etapa 1: identificar o ambiente {#identify-environment}

Localize o identificador para a instância e o ambiente do Commerce que você deseja conectar. Os espaços de dados e os locatários são isolados, portanto, não reutilize um identificador entre ambientes.

| Implantação | Identificador | Onde encontrá-lo |
| --- | --- | --- |
| [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local | ID de ambiente ou ID de espaço de dados SaaS (uma UUID) | No Administrador do Commerce, vá para **[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]** e selecione o espaço de dados de produção ou não produção. |
| [!DNL Adobe Commerce as a Cloud Service] | ID do locatário ou ID da instância (um valor curto e não UUID) e ID da célula | Em [!DNL Commerce Cloud Manager], ou no segmento de locatário do ponto de extremidade GraphQL da loja ou `config.json`. A ID da célula é a sua região. Por exemplo, na América do Norte é `na1` e na Europa é `eu1`. |
| [!DNL Adobe Commerce Optimizer] | Identificador de locatário ou instância atribuído, além do identificador de exibição (`X-View-Id`) | Confirme ambos os valores com seu representante [!DNL Adobe Commerce]. |

## Etapa 2: obter o endpoint {#get-endpoint}

Use o endpoint atribuído ao seu locatário e ambiente. Os padrões a seguir são somente para referência. O ponto de extremidade atribuído é autoritativo.

| Implantação | Padrão de ponto de extremidade |
| --- | --- |
| [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local (produção) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local (sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] (`<cell-id>` é sua região, como `na1`) | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer] (produção) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer] (sandbox) | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### Endpoints por região e ambiente {#endpoints}

[!DNL Adobe Commerce as a Cloud Service] e [!DNL Adobe Commerce Optimizer] usam os seguintes pontos de extremidade do Registro MCP e do Servidor de Autenticação MCP para autenticação do comprador. Para o endpoint do servidor MCP do consumidor, consulte a tabela nesta etapa.

| Serviço | Produção | Sandbox |
| --- | --- | --- |
| API GraphQL do registro MCP | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`, onde `<region>` é o código de duas letras da sua região. Consulte [pontos de extremidade do Registro MCP por região](#registry-endpoints). | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Retorno de chamada do Servidor de Autenticação MCP | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

Os ambientes de sandbox estão disponíveis apenas na América do Norte (NA), portanto, todas as regiões usam os endpoints de sandbox da América do Norte.

#### Endpoints do Registro MCP por região {#registry-endpoints}

Use o endpoint de produção para a região do seu locatário:

| Região | API GraphQL do registro de MCP de produção |
| --- | --- |
| América do Norte (NA) | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| União Europeia (UE) | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Reino Unido (UK) | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Singapura (SG) | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Austrália (AU) | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Índia (IN) | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Japão (JP) | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## Etapa 3: coletar os valores do cabeçalho {#headers}

Localize códigos de exibição de site, loja e loja no Administrador do Commerce em **[!UICONTROL Stores]** > **[!UICONTROL All Stores]**. Copie cada valor exatamente como configurado.

Se você usar o Servidor MCP do Shopper com [!DNL Adobe Brand Concierge], os códigos de exibição de site, loja e loja serão recuperados automaticamente.

| Cabeçalho | Descrição | Aplicável a |
| --- | --- | --- |
| `X-Environment-Id` | O identificador da [Etapa 1](#identify-environment). | Necessário para todas as implantações |
| `X-Website-Code` | Site a ser direcionado. Um padrão comum é `base`. | Necessário para todas as implantações |
| `X-Store-Code` | Armazenar grupo no destino. | Necessário para todas as implantações |
| `X-Store-View-Code` | Exibição de armazenamento que determina a localidade retornada e os dados de exibição de armazenamento relacionados. | Necessário para todas as implantações |
| `X-View-Id` | Identificador de exibição usado para roteamento de locatários. | Somente [!DNL Adobe Commerce Optimizer] |
| `X-Api-Key` | Chave da API pública do Commerce Services Connector para o ambiente de produção ou sandbox. | [!DNL Adobe Commerce] na infraestrutura em nuvem ou somente no local |
| `X-Magento-Admin-Endpoint` | URL do Commerce GraphQL, normalmente a URL de base da loja mais `/graphql`. Direciona o carrinho e as solicitações de check-out para o back-end do Commerce. | [!DNL Adobe Commerce] na infraestrutura em nuvem ou somente no local |
| `X-Customer-Group` | ID do grupo de clientes. O padrão é `0`, se omitido. | Opcional |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | Credenciais do agente, sessão do comprador e pesquisa de registro. `X-Mcp-Registry: true` é necessário para carregar as ferramentas personalizadas do comerciante. Consulte [Configurar um agente de IA para autenticação do comprador](authentication/aco-agent.md#headers). | [!DNL Adobe Commerce Optimizer] apenas autenticação do comprador |

>[!WARNING]
>
>`X-Api-Key` é a chave pública, não a metade privada do par de chaves do Commerce Services Connector. Não coloque chaves privadas ou outros segredos nos cabeçalhos de solicitação MCP.

## Etapa 4: inicializar a conexão {#initialize}

Envie uma solicitação `initialize` com os cabeçalhos necessários. Substitua os espaços reservados pelos valores do seu ambiente e adicione `X-Api-Key`, `X-Magento-Admin-Endpoint` ou `X-View-Id` se a implantação exigi-los.

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

Armazene o `Mcp-Session-Id` retornado e inclua-o em solicitações posteriores, conforme exigido pelo cliente MCP.

## Etapa 5: verificar a conexão {#verify}

1. Ligue para `tools/list` e confirme se as ferramentas esperadas aparecem.

   O conjunto de ferramentas varia de acordo com a implantação, a ativação de recursos e a configuração do locatário. Consulte [Disponibilidade por implantação](overview.md#availability).

1. Envie uma solicitação `product_search` básica.
1. Confirme se a resposta contém produtos da exibição de loja ou exibição de catálogo esperada para [!DNL Adobe Commerce Optimizer].

Confirme também o seguinte:

- A ID de ambiente ou locatário e os códigos de exibição de site, loja e loja correspondem à loja pretendida.
- A sincronização do catálogo foi concluída.
- Se [!DNL Product Recommendations] estiver habilitado, `product_recommendations` retornará resultados.
- As ferramentas de carrinho e de finalização são testadas somente em um ambiente de não produção.

Se uma verificação falhar, consulte [Solução de problemas](troubleshooting.md).

## Opcional: rotear por um domínio personalizado {#custom-domain}

Você pode usar um proxy reverso CDN para expor o ponto de extremidade MCP em um domínio que você controla, como `https://yourdomain.com/mcp`. Configure o proxy para rotear o caminho `/mcp` para o ponto de extremidade atribuído pelo Adobe e para passar ou definir os cabeçalhos necessários.

Coordene a configuração com seu provedor de CDN e representante do [!DNL Adobe Commerce] e verifique o ponto de extremidade, os cabeçalhos e a configuração de TLS.

## Próximas etapas {#next-steps}

- Revise a [Referência de ferramentas](tools-reference.md).
- [Crie ferramentas personalizadas](custom-tools/create-server.md) para a funcionalidade específica da empresa.
