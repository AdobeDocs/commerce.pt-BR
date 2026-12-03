---
title: Configurar a autenticação do consumidor para o Adobe Commerce Optimizer
description: Registre seu servidor de autorização OAuth 2.0 e seu cliente no Registro MCP, encaminhe os resultados de entrada para o Servidor de Autenticação MCP e faça com que suas ferramentas personalizadas solicitem a entrada do comprador em [!DNL Adobe Commerce Optimizer].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 22fcfefc59f343a04e289023495023c6b877f90f
workflow-type: tm+mt
source-wordcount: '2542'
ht-degree: 0%
---

# Configurar autenticação do comprador para [!DNL Adobe Commerce Optimizer]

A autenticação do comprador permite que os agentes de IA chamem suas ferramentas personalizadas em nome de um comprador conectado. Em [!DNL Adobe Commerce Optimizer], o comprador entra no **seu próprio** servidor de autorização OAuth 2.0:

- O Adobe nunca vê a senha do comprador.
- A Adobe obtém, criptografa, armazena e atualiza os tokens do comprador. Os agentes nunca recebem tokens de comprador. Eles só recebem um link de logon.
- Sua ferramenta personalizada recebe o token de acesso do comprador no cabeçalho `X-Tool-Authorization` e o valida como qualquer outra solicitação para suas APIs.

Esta página é para comerciantes. Os construtores de agentes seguem [Configurar um agente de IA para autenticação do comprador](aco-agent.md).

## Componentes {#components}

| Componente | Pertencente a | Função |
| --- | --- | --- |
| Servidor MCP do consumidor | Adobe | O ponto de extremidade `/mcp` chamado pelos agentes. Autentica agentes, chama suas ferramentas personalizadas e solicita tokens de comprador ao Servidor de autenticação MCP. |
| Registro MCP | Adobe | Armazena o registro do servidor e do cliente OAuth 2.0, o tempo de execução das ferramentas personalizadas e os registros do agente. Você chama a API do GraphQL. |
| Servidor de Autenticação MCP | Adobe | Executa o fluxo de código de autorização OAuth 2.0 com PKCE em relação ao servidor de autorização, armazena, criptografa e atualiza tokens de compradores e notifica agentes. |
| Seu servidor de autorização OAuth 2.0 | Comerciante | Faz o logon do comprador e emite tokens para o Servidor de autenticação MCP. |
| Sua página de redirecionamento (`redirect_uri`) | Comerciante | Recebe o código de autorização e o estado após o logon, os encaminha para o Servidor de Autenticação MCP e informa o comprador o resultado. |
| Agente de IA | Construtor de agente | Chama o Servidor MCP do consumidor, envia o comprador para entrar, recebe a notificação e tenta novamente. |

## Como funciona {#how-it-works}

1. O agente chama uma de suas ferramentas personalizadas no `/mcp` com suas credenciais de agente e a ID de sessão do comprador (`X-Session-Id`).
1. O servidor MCP do consumidor chama o tempo de execução das ferramentas personalizadas. A chamada não contém um token de comprador, portanto, seu tempo de execução responde HTTP `401`.
1. O servidor MCP do consumidor solicita ao servidor de autenticação MCP um token para este locatário, agente e sessão. Ainda não existe nenhum, portanto, a ferramenta retorna `auth_required` com um link de entrada (`authorizationUrl`).
1. O agente mostra o link para o comprador, que se conecta e consente com seu servidor de autorização.
1. O servidor de autorização redireciona o comprador para `redirect_uri`. Seu back-end encaminha a sequência de consulta, inalterada, para o retorno de chamada do servidor de autenticação MCP.
1. O Servidor de Autenticação MCP troca o código no seu ponto de extremidade de token, armazena os tokens e notifica o webhook do agente (`AUTHORIZED`).
1. O agente repete a mesma chamada de ferramenta com o mesmo `X-Session-Id`. O Servidor MCP do Comprador chama seu tempo de execução novamente com `X-Tool-Authorization: Bearer <shopper-access-token>`. Seu tempo de execução valida o token e retorna o resultado.

Chamadas posteriores com a mesma ID de sessão reutilizam o token. Quando o servidor emite tokens de atualização, o Servidor de autenticação MCP atualiza o token de acesso automaticamente para que o comprador não precise entrar novamente.

>[!NOTE]
>
>Os tokens do comprador são vinculados a um locatário, um agente e uma sessão do comprador.

## Antes de começar {#before-you-begin}

- A instância do [!DNL Adobe Commerce Optimizer] está integrada ao Servidor MCP do Shopper. Consulte [Acesso antecipado](../early-access.md).
- Você tem um servidor de autorização OAuth 2.0 para seus compradores que oferece suporte à concessão de código de autorização com PKCE (`S256`) e clientes confidenciais (autenticação básica de cliente HTTP).
- Você tem um site HTTPS público, no qual pode hospedar a página de redirecionamento.
- Seu tempo de execução de ferramentas personalizadas foi implantado. Consulte [Criar um servidor de ferramentas personalizadas](../custom-tools/create-server.md).
- Você tem as credenciais OAuth de servidor para servidor fornecidas pela Adobe para obter um token de serviço IMS. Você envia esse token para o Registro MCP e para o retorno de chamada do Servidor de autenticação MCP.

### Informações necessárias {#required-information}

| Informações | Descrição | Exemplo |
| --- | --- | --- |
| ID do inquilino | A ID da instância do [!DNL Adobe Commerce Optimizer], que os agentes enviam em `X-Environment-Id`. Use o mesmo valor em cada registro. | `89136eae-ac79-40d7-984c-39baa7dd4e9f` |
| ID da Visualização | Seu identificador de visualização [!DNL Adobe Commerce Optimizer] (`X-View-Id`). | `<your-view-id>` |
| URL da vitrine | URL HTTPS público da loja (`websiteUrl`). | `https://www.example.com` |
| Endpoint de autorização | URL HTTPS onde os compradores fazem logon. | `https://login.example.com/oauth2/authorize` |
| Endpoint do token | URL HTTPS que emite tokens, acessíveis a partir da Internet. | `https://login.example.com/oauth2/token` |
| ID do cliente e segredo do cliente | Um cliente confidencial que você cria em seu servidor de autorização para o Servidor MCP do consumidor. | `smcp-client` |
| URI de redirecionamento | A página do site que recebe o comprador após entrar. Consulte [Etapa 6](#redirect-page). | `https://www.example.com/oauth/smcp-callback` |
| Escopos (opcional) | Escopos do OAuth 2.0 de que suas ferramentas personalizadas precisam. | `openid orders:read` |
| URL de tempo de execução | O ponto de extremidade MCP do tempo de execução das ferramentas personalizadas em [!DNL Adobe I/O Runtime]. Consulte [Etapa 2](#custom-tools). | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>` |
| Credenciais de serviço IMS | Credenciais de servidor para servidor do OAuth para chamar o Registro MCP e o retorno de chamada do Servidor de Autenticação MCP. | Fornecido pela Adobe |

### Endpoints por ambiente {#endpoints}

| Serviço | Produção | Sandbox |
| --- | --- | --- |
| Servidor MCP do consumidor (agentes) | `https://commerce-storefront.adobe.io/mcp` | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| API GraphQL do registro MCP | UE: `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql`<br>NA: `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Retorno de chamada do Servidor de Autenticação MCP | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

>[!TIP]
>
>Comece no ambiente de sandbox. Os registros são por ambiente. Repita-as na produção quando estiver pronto para entrar em funcionamento.

## Etapa 1: obter um token de serviço IMS {#ims-token}

Solicite um token com as credenciais OAuth Server-to-Server que a Adobe fornece no [!DNL Adobe Developer Console]:

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<your-client-id>' \
  --data-urlencode 'client_secret=<your-client-secret>' \
  --data-urlencode 'scope=<your-adobe-scopes>'
```

Envie cada solicitação de Registro MCP como um GraphQL `POST` para o registro de seu ambiente, com o token no cabeçalho `Authorization: Bearer`. Para verificar seu acesso, execute:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "query { getOAuth2ServerTenant(tenantId: \"<tenant-id>\") { tenantId } }"}'
```

A resposta retorna `null` até que você registre seu servidor de autorização na [Etapa 3](#register-server). Transmita segredos como variáveis do GraphQL em vez de em linha.

## Etapa 2: Registre suas ferramentas personalizadas {#custom-tools}

Somente ferramentas personalizadas podem solicitar entrada do comprador em [!DNL Adobe Commerce Optimizer]. Registre primeiro o endpoint de MCP de seu tempo de execução de ferramentas personalizadas:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: CustomToolsInput!) { onboardCustomTools(input: $input) { success error } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "runtimeUrl": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>",
        "createdBy": "<your-name>"
      }
    }
  }'
```

O Registro usa a URL exata fornecida e não anexa `/mcp`. Depois de implantar as alterações na ferramenta, chame `refreshCustomTools(tenantId: "<tenant-id>")`.

<!-- TBD (SME): Link the ACO custom tools setup guide when it is published. -->

## Etapa 3: preparar o servidor de autorização OAuth 2.0 {#prepare-server}

Crie um **cliente confidencial** para o Servidor MCP do Shopper em seu servidor de autorização e verifique estes requisitos:

| Requisito | Detalhes |
| --- | --- |
| Endpoint de autorização | URL `https://` absoluta que dá suporte a `response_type=code` com PKCE `S256`. Ele ainda não deve conter nenhum parâmetro que o Servidor de Autenticação MCP adicione (`response_type`, `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method`, `scope`) e não deve conter um fragmento (`#`). |
| URI de redirecionamento | Sua página de redirecionamento ([Etapa 6](#redirect-page)), exatamente como você a registra na [Etapa 5](#register-client). |
| Endpoint do token | URL `https://` absoluta em um host público. Os hosts que resolvem para endereços privados, de loopback, de link local ou outros endereços reservados são recusados. Aceita autenticação básica de cliente HTTP (`client_secret_basic`) com um corpo de formulário para `grant_type=authorization_code` (com `code`, `redirect_uri` e `code_verifier`) e `grant_type=refresh_token`. Respostas em 5 segundos. |
| Resposta do token | Contém um `access_token` e `token_type` `Bearer` não vazios. `expires_in` deve ser mais longo que 5 minutos, pois os tokens são atualizados 5 minutos antes de expirarem. Sem `expires_in`, 30 minutos são assumidos. `refresh_token` é opcional, mas recomendado: sem ele, o comprador entra novamente quando o token de acesso expira. `scope` é opcional e, quando presente, deve ser uma cadeia de caracteres separada por espaços. Os escopos concedidos são lidos a partir dele ou da declaração `scope` do token de acesso (JWT). Se o servidor conceder menos escopos do que o solicitado, o logon ainda será bem-sucedido somente com os escopos concedidos. |
| Escopos (opcional) | Publicar metadados do servidor de autorização (RFC 8414) em `https://<storefront-host>/.well-known/oauth-authorization-server` com `scopes_supported`. O Registro o lê ao registrar escopos ([Etapa 5](#register-client)). Se o servidor de autorização for executado em um domínio diferente da loja, roteie `/.well-known/oauth-authorization-server` da CDN da loja para o servidor de autorização. |

## Etapa 4: Registre seu servidor de autorização OAuth 2.0 {#register-server}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ServerTenantInput!) { registerOAuth2ServerTenant(input: $input) { tenantId authorizationEndpoint tokenEndpoint createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "authorizationEndpoint": "https://login.example.com/oauth2/authorize",
        "tokenEndpoint": "https://login.example.com/oauth2/token",
        "type": "ACO",
        "storefronts": [
          {
            "viewId": "<view-id>",
            "locale": "en_US",
            "websiteUrl": "https://www.example.com",
            "privacyPolicyUrl": "https://www.example.com/privacy",
            "termsOfServiceUrl": "https://www.example.com/terms"
          }
        ]
      }
    }
  }'
```

| Campo | Obrigatório | Notas |
| --- | --- | --- |
| `tenantId` | Sim | Sua ID de locatário (`X-Environment-Id`). |
| `authorizationEndpoint` | Sim | URL `https://` absoluta. Consulte [Etapa 3](#prepare-server). |
| `tokenEndpoint` | Sim | URL `https://` absoluta em um host público. Consulte [Etapa 3](#prepare-server). |
| `type` | Com `storefronts` | `ACO` |
| `storefronts` | Se você usar escopos | Uma entrada por exibição [!DNL Adobe Commerce Optimizer]. Cada entrada precisa de `viewId`. Todas as URLs são `https://` URLs absolutas. A primeira loja com `websiteUrl` é usada para ler os metadados dos escopos. |
| `customerAccountType` | Não | `GLOBAL` ou `WEBSITE`: como as contas de cliente são compartilhadas. |

>[!CAUTION]
>
>Registrar novamente para o mesmo locatário substitui todos os campos, exceto `createdAt`. Os campos que você deixar de fora serão limpos, portanto, sempre envie o registro completo.

## Etapa 5: Registre seu cliente OAuth 2.0 {#register-client}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ClientTenantInput!) { registerOAuth2ClientTenant(input: $input) { tenantId redirectUri clientId scopes secretRotatedAt previousSecretExpiresAt createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "redirectUri": "<redirect-uri>",
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>"
      }
    }
  }'
```

- `redirectUri` é **sua** página de redirecionamento ([Etapa 6](#redirect-page)), não uma URL do Adobe. Ele deve corresponder ao URI de redirecionamento configurado para o cliente em seu servidor de autorização.
- O segredo do cliente é criptografado antes de ser armazenado e nunca é retornado ou registrado.
- `scopes` é opcional. Cada escopo tem de 1 a 256 caracteres ASCII imprimíveis, exceto espaço, `"` e `\`. É possível registrar no máximo 50 escopos distintos. As duplicatas são removidas e os escopos diferenciam maiúsculas de minúsculas. Registrar o servidor primeiro ([Etapa 4](#register-server)) com uma vitrine `websiteUrl`: cada escopo deve ser listado em `scopes_supported` de `https://<websiteUrl-host>/.well-known/oauth-authorization-server`, que é lido com um tempo limite de 5 segundos e sem os seguintes redirecionamentos.
- Os escopos são corrigidos por ID de cliente. Para alterá-los, crie um novo cliente no servidor de autorização e registre a ID do cliente e o segredo.

### Erros do Registro {#registry-errors}

| Código | Significado | O que fazer |
| --- | --- | --- |
| `BAD_REQUEST` | Um campo está ausente ou não é válido, por exemplo, não é uma URL `https`, um escopo inválido ou um escopo sem suporte. A mensagem nomeia o campo, nunca o segredo. | Corrija o campo e envie a solicitação novamente. Nada foi armazenado. |
| `INTERNAL_ERROR` | `Secret encryption is temporarily unavailable, try again later` ou outro erro de servidor. | Tente novamente mais tarde. É seguro tentar novamente. |

## Etapa 6: hospedar a página de redirecionamento {#redirect-page}

Após entrar, o servidor de autorização redireciona o navegador do comprador para o `redirect_uri` com `code` e `state` ou com `error` e `state`. Em **seu servidor**, a página deve:

1. Encaminhar a cadeia de caracteres de consulta **inalterada** para o retorno de chamada do Servidor de Autenticação MCP, `GET https://<mcp-auth-server-host>/oauth2/callback?<original-query-string>`, com `Authorization: Bearer <ims-service-token>`.
1. Redirecione o navegador (`302`) para uma página de resultado cuja URL tenha **não** `code` ou `state` e mostre uma mensagem com base no resultado. Consulte [Mensagens para o comprador](#shopper-messages). Se o comprador atualizar a página de resultados, o retorno de chamada não será enviado novamente.

Exemplo de manipulador de redirecionamento (Node.js e Express):

```javascript
// Your redirect_uri, for example https://www.example.com/oauth/smcp-callback
app.get("/oauth/smcp-callback", async (req, res) => {
  const queryStart = req.originalUrl.indexOf("?");
  const query = queryStart >= 0 ? req.originalUrl.slice(queryStart) : "";
  const response = await fetch(`https://<mcp-auth-server-host>/oauth2/callback${query}`, {
    headers: { Authorization: `Bearer ${await getImsServiceToken()}` },
  });
  const result = await response.json();
  const outcome =
    result.status === "AUTHORIZED" ? "signed-in"
    : result.status === "DENIED" ? "declined"
    : result.error === "invalid_state" ? "expired"
    : "failed";
  // The result page URL carries no code or state, so a refresh does not repeat the callback.
  res.redirect(302, `/oauth/smcp-result?outcome=${outcome}`);
});
```

### Respostas de retorno de chamada {#callback-responses}

| Situação | HTTP | Resposta | O que significa |
| --- | --- | --- | --- |
| Conectado | `200` | `{"status":"AUTHORIZED"}` | Os tokens são armazenados e o agente é notificado. |
| O comprador ou o servidor de autorização negou a solicitação | `200` | `{"status":"DENIED","error":"access_denied"}` (exemplo) | Nada é armazenado e o agente é notificado. `error` é o código de erro OAuth 2.0 retornado pelo servidor. Ele é omitido quando o código não é um erro OAuth 2.0 padrão. |
| Seu servidor concede menos escopos do que o solicitado | `200` | `{"status":"AUTHORIZED"}` | Os tokens são armazenados somente com os escopos concedidos e o agente é notificado. Sua ferramenta personalizada manipula chamadas que precisam de um escopo ausente ([Etapa 7](#custom-tool-responses)). Verifique os escopos que o servidor concede a este cliente. |
| `code` ou `error` ausente, repetido ou extra | `400` | `invalid_request` | Encaminhar a sequência de consulta original inalterada. |
| Estado desconhecido, expirado ou usado | `400` | `invalid_state` | Os links de entrada são válidos por 10 minutos e podem ser usados uma vez. Inicie uma nova entrada. |
| O endpoint do token rejeitou o código | `400` | `invalid_grant` | Inicie uma nova entrada. |
| Cliente configurado incorretamente | `502` | `server_error` | Corrija seu registro ou servidor de autorização e inicie uma nova entrada. Consulte [Solução de problemas](#troubleshooting). |
| Dependência indisponível | `503` | `temporarily_unavailable` | Inicie uma nova entrada. Se a nova tentativa retornar `invalid_state`, a tentativa já foi usada. |

As respostas de erro (`4xx` e `5xx`) são JSON, `{"error": "<code>", "error_description": "..."}`. A tabela mostra o código `error`.

### Mensagens para o comprador {#shopper-messages}

Mostrar ao comprador uma mensagem para cada resultado:

| Resultado | Resposta de retorno de chamada | Mensagem sugerida |
| --- | --- | --- |
| Conectado | `"status": "AUTHORIZED"` | Você está conectado. Você pode voltar para a conversa. |
| Recusado | `"status": "DENIED"` | Acesso recusado. Você pode tentar novamente a partir da conversa. |
| O link expirou ou já foi usado | `"error": "invalid_state"` | Este link expirou ou já foi usado. Solicite um novo item da conversa. |
| Qualquer outro erro ou nenhuma resposta | Qualquer outro erro ou tempo limite | Não foi possível concluir o logon. Tente novamente a partir da conversa. |

## Etapa 7: Faça com que suas ferramentas personalizadas solicitem entrada do comprador {#custom-tool-responses}

Responda a cada solicitação do servidor MCP do consumidor da seguinte maneira:

| Solicitação | Responder com |
| --- | --- |
| `initialize`, `tools/list` | Uma resposta normal. Nunca responda `401` aqui para um comprador ausente: um `401` em `initialize` significa que as credenciais de serviço do Servidor MCP do Comprador foram rejeitadas. |
| `tools/call` para uma ferramenta que precisa de um comprador, sem `X-Tool-Authorization` ou com um token que não é válido ou que expirou | Status HTTP `401`. O servidor MCP do consumidor inicia então o logon do comprador. |
| `tools/call` com `X-Tool-Authorization: Bearer <shopper-access-token>` | Valide o token em relação ao servidor de autorização (assinatura ou introspecção, expiração, público-alvo e escopos), identifique o comprador a partir dele e retorne o resultado. |
| `tools/call` com um token válido que não tem um escopo de que a ferramenta precisa | Um resultado normal da ferramenta que explica a permissão ausente. Não responda `401`, pois entrar novamente concede os mesmos escopos. |
| `tools/call` para uma ferramenta que não precisa de um comprador | Um resultado normal. |

>[!IMPORTANT]
>
>Identifique o comprador somente pelo token validado, nunca pelos argumentos da ferramenta. Se o seu tempo de execução ainda responder `401` na nova tentativa com um token, o agente receberá `auth_unavailable`, não um novo link de entrada.

## Etapa 8: verificar a configuração {#verify}

1. Consulte o registro do servidor e verifique os endpoints e as vitrines:

   ```bash
   curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
     -H 'Content-Type: application/json' \
     -H 'Authorization: Bearer <ims-service-token>' \
     -d '{
       "query": "query($tenantId: String!) { getOAuth2ServerTenant(tenantId: $tenantId) { tenantId authorizationEndpoint tokenEndpoint type storefronts { viewId websiteUrl } } }",
       "variables": { "tenantId": "<tenant-id>" }
     }'
   ```

1. Se você usar escopos, verifique se `https://<storefront-host>/.well-known/oauth-authorization-server` os lista.

1. Com o agent builder, execute o teste completo na sandbox:

   1. Chame uma ferramenta personalizada que precise de um comprador, com um novo `X-Session-Id`. Esperado `auth_required`.
   1. Abra o `authorizationUrl` em um navegador e entre com um comprador de teste.
   1. Confirme se a página de redirecionamento mostra a mensagem de êxito e se o retorno de chamada retornou `AUTHORIZED`.
   1. Confirme se o webhook do agente recebe `{"status": "AUTHORIZED"}` com o mesmo `state`.
   1. Repita a chamada de ferramenta com o mesmo `X-Session-Id`. Espere os dados do comprador.
   1. Chame a ferramenta novamente mais tarde com o mesmo `X-Session-Id`. Nenhuma nova entrada é necessária.

   Seu tempo de execução recebe `X-Tool-Authorization` somente na tentativa, e o agente nunca vê um token de comprador.

## Mantenha seu registro {#maintain}

| Tarefa | Como |
| --- | --- |
| Alternar o segredo do cliente (recomendado uma vez por ano) | &#x200B;1. Adicione um novo segredo ao cliente no servidor de autorização e mantenha o antigo.<br>2. Chame `rotateOAuth2ClientSecret`, conforme mostrado após esta tabela. O segredo anterior ainda é usado como um fallback por 7 dias.<br>3. Remova o segredo antigo do servidor de autorização nesses 7 dias. |
| Alterar escopos | Crie um novo cliente no servidor de autorização e registre a ID de cliente e o segredo ([Etapa 5](#register-client)). Os tokens emitidos para o cliente antigo continuam funcionando até expirarem. |
| Atualizar pontos de extremidade ou frentes de loja | Registre novamente com a entrada completa ([Etapa 4](#register-server)). |
| Remover autenticação do comprador | Chame as mutações de exclusão, como mostrado após essa tabela. |

Gire o segredo do cliente:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($secret: String!) { rotateOAuth2ClientSecret(input: { tenantId: \"<tenant-id>\", clientSecret: $secret }) { tenantId clientId secretRotatedAt previousSecretExpiresAt } }",
    "variables": { "secret": "<new-client-secret>" }
  }'
```

Remova a autenticação do comprador e o registro de ferramentas personalizadas:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteOAuth2ClientTenant(tenantId: \"<tenant-id>\") deleteOAuth2ServerTenant(tenantId: \"<tenant-id>\") deleteCustomTools(tenantId: \"<tenant-id>\") { success error } }"}'
```

## Limites e tempos limite {#limits}

| Item | Valor |
| --- | --- |
| Link de entrada (`state`) | Válido por 10 minutos. Pode ser usado uma vez. |
| Atualização do token de acesso | 5 minutos antes da expiração. 30 minutos é presumido sem `expires_in`. |
| Atualizar retenção de token | 365 dias após a última armazenagem. |
| Endpoint do token | 5 segundos por solicitação. Deve estar em um host público. |
| Segredo do cliente após rotação | O segredo anterior é mantido como um fallback por 7 dias. |
| Escopos | No máximo 50 escopos distintos, cada um com 1-256 caracteres. |
| Descoberta de ferramentas personalizadas | 15 segundos, 4 MB por resposta, 8 MB no total e 1000 ferramentas. |

## Solução de problemas {#troubleshooting}

| Problema | Solução |
| --- | --- |
| Falha no registro de escopos com `BAD_REQUEST`. | Registre o servidor primeiro, com uma loja que tenha um `websiteUrl`. `https://<websiteUrl-host>/.well-known/oauth-authorization-server` deve responder em 5 segundos, sem redirecionamentos, e listar cada escopo em `scopes_supported`. O registro da mesma ID do cliente com escopos diferentes é rejeitado. Use um novo cliente. |
| O retorno de chamada retorna `502` `server_error`. | O registro do cliente ou o servidor de autorização está configurado incorretamente. Verifique se a ID do cliente e o segredo correspondem ao seu servidor de autorização e se o ponto de extremidade do token é público e responde com `access_token`, `token_type` `Bearer` e um `expires_in` por mais de 5 minutos. |
| O agente obtém `auth_unavailable` em vez de um link de entrada. | Verifique se o servidor de autorização ([Etapa 4](#register-server)) e o cliente ([Etapa 5](#register-client)) estão registrados para este locatário e se o ponto de extremidade de autorização não tem nenhum fragmento (`#`) e ainda não contém parâmetros OAuth 2.0 como `client_id` ou `scope`. Verifique também se o tempo de execução aceita o token do comprador na tentativa. |
| O retorno de chamada retorna `invalid_state`. | O link expirou (10 minutos), já foi usado ou a solicitação foi encaminhada duas vezes. Permita que o agente chame a ferramenta novamente para obter um novo link. |

### Perguntas frequentes {#faq}

**Os agentes já viram a senha ou os tokens do comprador?**

Não. O comprador entra no servidor de autorização. O Adobe armazena os tokens criptografados e os envia somente para suas ferramentas personalizadas.

**Quais ferramentas solicitam a entrada do comprador?**

Somente ferramentas personalizadas que respondam HTTP `401` em `tools/call`. Consulte [Etapa 7](#custom-tool-responses).

**Preciso atualizar os tokens?**

Não, mas sem eles, o comprador se conecta novamente sempre que o token de acesso expira.

**O ponto de extremidade do meu token pode estar em uma rede privada?**

Não. Ele deve ser resolvido somente para endereços públicos, usar `https://` e estar acessível pela Internet.

## Próxima etapa {#next-step}

Compartilhe sua ID de locatário, ID de exibição e o ponto de extremidade do Servidor MCP do Comprador com os construtores de agentes, que seguem [Configurar um agente de IA para autenticação do comprador](aco-agent.md).
