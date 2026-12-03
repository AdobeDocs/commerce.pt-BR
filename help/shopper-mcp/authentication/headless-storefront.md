---
title: Preparar uma página de entrada da frente de loja headless
description: Implemente a entrega do OAuth 2.0 para agentes de IA nas páginas de entrada e criação de conta de uma loja headless personalizada com a API do GraphQL [!DNL Adobe Commerce].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 0%
---

# Preparar uma página de entrada da loja headless

Se sua loja não foi criada na Commerce Storefront com a tecnologia [!DNL Edge Delivery Services], implemente este contrato nas páginas de entrada e criação de conta. As páginas concluem a solicitação do OAuth 2.0 com a API do GraphQL [!DNL Adobe Commerce].

1. Leia os parâmetros da solicitação na string de consulta da página de logon:

   | Parâmetro | Obrigatório | Descrição |
   | --- | --- | --- |
   | `response_type` | Sim | Deve ser `code`. |
   | `client_id` | Sim | ID do cliente OAuth 2.0 registrado no Administrador do Commerce. |
   | `redirect_uri` | Sim | Deve corresponder exatamente a um URI de redirecionamento registrado para o cliente. |
   | `code_challenge` | Sim | desafio de código PKCE. |
   | `code_challenge_method` | Sim | Deve ser `S256`. |
   | `scope` | Não | Escopos separados por espaço. Sem ele, os escopos permitidos do cliente se aplicam. |
   | `state` | Não | Retornado inalterado ao cliente. |

1. Mantenha os parâmetros enquanto o comprador se conecta ou cria uma conta, por exemplo, em `sessionStorage` para a guia do navegador atual. Eles não contêm segredo.

1. Faça com que o comprador entre como de costume, por exemplo, com a mutação `generateCustomerToken`.

1. Chame a mutação `issueOauthAuthorizationCode` por HTTPS, com o token do cliente no cabeçalho `Authorization: Bearer`:

   ```graphql
   mutation {
     issueOauthAuthorizationCode(input: {
       client_id: "<client_id>"
       redirect_uri: "<redirect_uri>"
       scope: "<scope>"
       state: "<state>"
       code_challenge: "<code_challenge>"
       code_challenge_method: "S256"
     }) {
       redirect_url
     }
   }
   ```

1. Enviar o navegador para `redirect_url`, por exemplo, com `window.location.assign()`. A URL transporta `code`, `state` e `iss` ou um OAuth 2.0 `error` manipulado pelo agente. O código pode ser usado uma vez e expira após cinco minutos.

Se a mutação retornar um erro de GraphQL, não redirecione. Em vez disso, mostre o erro ao comprador. Isso acontece quando o cliente ou o URI de redirecionamento não é válido, a solicitação não usa HTTPS ou o token não é um token do cliente.

Para permitir que os compradores vejam e removam os agentes vinculados por eles, por exemplo, na página da conta, use a consulta `customerOauthAuthorizations` e a mutação `revokeOauthAuthorization(client_id)`.

## Próxima etapa {#next-step}

Retorne a [Configurar a autenticação do comprador](../authentication.md#activate) e ativar o MCP do Comprador.
