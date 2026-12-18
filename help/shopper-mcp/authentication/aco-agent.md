---
title: Configurar um agente de IA para autenticação do consumidor no Adobe Commerce Optimizer
description: Integre seu agente de IA com o Registro MCP, envie credenciais de agente e uma sessão do comprador para o Servidor MCP do Comprador, manipule solicitações de entrada, receba notificações de webhook e tente fazer chamadas de ferramenta novamente para [!DNL Adobe Commerce Optimizer] comerciantes.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 0%
---

# Configurar um agente de IA para autenticação do comprador

Use este guia para adicionar a entrada do comprador a um agente de IA que chama o Servidor MCP do Comprador de um comerciante [!DNL Adobe Commerce Optimizer]. Você aprenderá a integrar o agente e incluir suas credenciais e uma ID de sessão do comprador nas solicitações. O guia também mostra como lidar com solicitações de logon, receber notificações e tentar novamente

Para saber como o fluxo funciona e o que o comerciante configura, consulte [Como funciona](aco-merchant.md#how-it-works).

## Antes de começar {#before-you-begin}

- Você tem as credenciais OAuth de servidor para servidor fornecidas pela Adobe para obter um token de serviço IMS para a API do Registro MCP. Consulte [Obter um token de serviço IMS](aco-merchant.md#ims-token).
- Você tem um terminal HTTPS público que pode receber notificações de webhook.
- Você tem um local para armazenar um segredo (a chave da API do agente), como um gerenciador de segredos.
- Do comerciante, você tem a ID do locatário (`X-Environment-Id`) e a ID da exibição (`X-View-Id`).

Para as URLs do Servidor MCP do Comprador e do Registro MCP, consulte [Obter o ponto de extremidade](../connect.md#get-endpoint) e [Pontos de extremidade por região e ambiente](../connect.md#endpoints).

## Etapa 1: Registrar seu agente {#register-agent}

Chame `onboardAgent` no Registro MCP com a URL do webhook:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { onboardAgent(input: { webhookUrl: \"https://agent.example.com/smcp/webhook\" }) { agentId apiKey } }"}'
```

- `webhookUrl` é uma URL `https://` absoluta em um host público, com no máximo 2048 caracteres. Consulte [Etapa 4](#webhook).
- A resposta contém `agentId` e `apiKey` (64 caracteres hexadecimais minúsculos). Sempre envie a chave exatamente como retornado.
- Um registro de agente não está vinculado a um comerciante. Use as mesmas credenciais para cada locatário do [!DNL Adobe Commerce Optimizer].

>[!WARNING]
>
>A chave de API é exibida apenas uma vez. Armazene-o em um gerenciador de segredos. Nunca o coloque em controle de origem, URLs ou logs.

## Etapa 2: enviar credenciais de agente e uma sessão de comprador {#headers}

Envie estes cabeçalhos em cada chamada para o Servidor MCP do Comprador:

| Cabeçalho | Obrigatório | Valor |
| --- | --- | --- |
| `X-Agent-ID` | Sempre | Seu `agentId`. |
| `X-Agent-Key` | Sempre | Seu `apiKey`, exatamente como retornado no registro. |
| `X-Environment-Id` | Sempre | A ID do locatário do comerciante. |
| `X-View-Id` | Sempre | A ID de visualização [!DNL Adobe Commerce Optimizer] do comerciante. Necessário para rotear a chamada como [!DNL Adobe Commerce Optimizer]. |
| `X-Session-Id` | Quando uma ferramenta precisa de um comprador | Sua ID para a conversa do comprador: pelo menos 32 caracteres de `A-Z`, `a-z`, `0-9`, `.`, `_` e `-`. Envie-o em cada chamada dessa conversa. |
| `X-Mcp-Registry` | Sempre | `true`. O servidor MCP do comprador lê o registro do comerciante no registro MCP. Sem esse cabeçalho, as ferramentas personalizadas do comerciante não são carregadas e o logon do comprador não está disponível. |

```bash
curl -X POST 'https://commerce-storefront-sandbox.adobe.io/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Agent-ID: <agent-id>' \
  -H 'X-Agent-Key: <agent-api-key>' \
  -H 'X-Environment-Id: <merchant-tenant-id>' \
  -H 'X-View-Id: <merchant-view-id>' \
  -H 'X-Session-Id: <shopper-session-id>' \
  -H 'X-Mcp-Registry: true' \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": { "name": "<custom-tool-name>", "arguments": {} },
    "id": 1
  }'
```

- Gerar IDs de sessão com um gerador aleatório seguro, por exemplo `python3 -c "import secrets; print(secrets.token_urlsafe(32))"` (43 caracteres).
- Trate a ID da sessão como um cookie de sessão: impensável, nunca em URLs ou logs e nunca compartilhado entre os compradores.
- Uma ID de sessão pertence ao seu agente. Se outro agente enviar a mesma ID de sessão, ele receberá uma sessão separada e seu próprio logon.
- Reutilize a mesma ID de sessão para reutilizar o logon do comprador. Quando o token de acesso estiver dentro de 5 minutos após a expiração, a próxima chamada o atualizará ou solicitará que o comprador entre novamente se não houver um token de atualização utilizável. Use uma nova ID de sessão para começar novamente, por exemplo, quando o comprador sair ou outro comprador usar o agente.
- Credenciais de agente ausentes ou incorretas retornam HTTP `401` com `{"error": "unauthorized", "message": "Invalid agent credentials."}`.

## Etapa 3: lidar com solicitações de entrada {#sign-in-requests}

Quando uma ferramenta não pode ser executada sem um comprador conectado, o resultado da ferramenta tem `isError: true` e seu conteúdo de texto é um objeto JSON:

```json
{
  "error": "auth_required",
  "authorizationUrl": "https://login.example.com/oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&state=Qm9...&code_challenge=E9M...&code_challenge_method=S256",
  "state": "Qm9...",
  "expiresAt": "2026-01-15T10:10:00.000Z",
  "hint": "The shopper must log in. Send the shopper to authorizationUrl, then retry this tool call with the same X-Session-Id after your webhook is notified for this state."
}
```

| `error` | Quando | O que fazer |
| --- | --- | --- |
| `auth_required` | O comprador ainda não entrou ou precisa entrar novamente. | Mostre `authorizationUrl` ao comprador. Ela expira às `expiresAt`, após 10 minutos. Lembre-se de `state` para esta conversa e aguarde o webhook ([Etapa 4](#webhook)). |
| `session_id_required` | `X-Session-Id` está ausente ou malformado. | Envie um `X-Session-Id` válido e tente novamente. |
| `auth_unavailable` | A entrada está temporariamente indisponível, ou o tempo de execução do comerciante rejeitou o token do comprador. | Tente novamente mais tarde. Se o erro persistir, entre em contato com o comerciante. |

>[!NOTE]
>
>Nunca passe os tokens do comprador sozinho. As ferramentas não aceitam um argumento `auth_token`, e o cabeçalho `Authorization` enviado nunca é encaminhado para [!DNL Adobe Commerce] ou para ferramentas personalizadas.

## Etapa 4: receber notificações do webhook {#webhook}

Quando o logon é concluído, o Servidor de Autenticação MCP envia:

```http
POST https://agent.example.com/smcp/webhook
Content-Type: application/json

{"tenantId": "<merchant-tenant-id>", "state": "Qm9...", "status": "AUTHORIZED"}
```

| `status` | Quando | `error` |
| --- | --- | --- |
| `AUTHORIZED` | O comprador conectado e os tokens são armazenados. | Ausente |
| `DENIED` | O comprador ou o servidor de autorização do comerciante negou a solicitação. | O código de erro OAuth 2.0, por exemplo `access_denied` ou `invalid_scope`. Ausente quando o servidor de autorização retornou um código não padrão. |
| `FAILED` | Não foi possível concluir a entrada. | `invalid_grant`, `temporarily_unavailable` ou `server_error` |

- Responda com qualquer `2xx` em 5 segundos. `5xx` respostas, tempos limite e erros de conexão são repetidos, com 3 tentativas no total e backoff exponencial de 0,5 segundos. `3xx` e `4xx` respostas não são repetidas e os redirecionamentos não são seguidos.
- A entrega é o melhor esforço. Se nenhuma notificação for recebida, deixe o comprador informá-lo de que a ação foi concluída e tente novamente de qualquer maneira.
- Use `tenantId` e `state` para encontrar a conversa.

>[!IMPORTANT]
>
>As notificações não são assinadas e nunca contêm tokens ou a ID da sessão. Trate-os como um sinal a ser tentado novamente, não como prova de logon.

## Etapa 5: repetir a chamada de ferramenta {#retry}

| Notificação | Próxima etapa |
| --- | --- |
| `AUTHORIZED` | Tente novamente a mesma chamada de ferramenta com os mesmos `X-Session-Id` e cabeçalhos. O servidor MCP do consumidor agora transmite o token do comprador para a ferramenta personalizada. |
| `DENIED` | Verificar `error`. Por `access_denied` ou sem erros, informe ao comprador que a entrada foi cancelada. Chamar a ferramenta novamente inicia um novo logon. Para `temporarily_unavailable`, tente novamente mais tarde. Para qualquer outro código, por exemplo `invalid_scope`, `unauthorized_client` ou `server_error`, o comerciante deve corrigir sua configuração primeiro. Não tente novamente em um loop. |
| `FAILED` | Para `invalid_grant` ou `temporarily_unavailable`, chame a ferramenta novamente para iniciar uma nova entrada. Para `server_error`, o comerciante deve corrigir sua configuração primeiro. |

## Gerenciar credenciais do agente {#manage}

Gire a chave de API:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { rotateAgentApiKey(agentId: \"<agent-id>\") { agentId apiKey } }"}'
```

A nova chave é exibida apenas uma vez. A chave anterior continua funcionando até que as validações em cache expirem, por até 2 minutos (120 segundos).

Exclua o agente:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteAgent(agentId: \"<agent-id>\") }"}'
```

## Solução de problemas {#troubleshooting}

| Problema | Solução |
| --- | --- |
| O agente obtém HTTP `401` `Invalid agent credentials.` | Verifique `X-Agent-ID` e `X-Agent-Key` e se a chave não foi girada e o agente não foi excluído. |
| `onboardAgent` ou `rotateAgentApiKey` falha com `Agent key generation is temporarily unavailable`. | Nenhum agente ou chave foi criado ou alterado. Tente a chamada novamente mais tarde. |
| As ferramentas personalizadas do comerciante estão ausentes em `tools/list`. | Enviar `X-Mcp-Registry: true`. As ferramentas personalizadas são carregadas somente do Registro MCP. |
| O agente obtém `auth_unavailable` em vez de um link de entrada. | Verifique se você enviou `X-Mcp-Registry: true`. Se você fizer isso, o registro ou o tempo de execução do comerciante será configurado incorretamente. Consulte a [solução de problemas do comerciante](aco-merchant.md#troubleshooting). |
| O webhook nunca chega. | Verifique se a URL do webhook é uma URL `https://` pública, responde a `2xx` em 5 segundos e não redireciona. A entrega é o melhor esforço, portanto, repita a chamada de ferramenta assim mesmo. |

## Limites {#limits}

| Item | Valor |
| --- | --- |
| Link de entrada (`state`) | Válido por 10 minutos. Pode ser usado uma vez. |
| `X-Session-Id` | Pelo menos 32 caracteres de `A-Z`, `a-z`, `0-9`, `.`, `_` e `-`. |
| Webhook | 3 tentativas, 5 segundos cada, retrocesso exponencial de 0,5 segundos. |
| URL do Webhook | `https://`, host público, no máximo 2048 caracteres. |

## Próxima etapa {#next-step}

[Conecte-se ao Servidor MCP do Comprador](../connect.md) e verifique se as ferramentas personalizadas do comerciante aparecem em `tools/list`.
