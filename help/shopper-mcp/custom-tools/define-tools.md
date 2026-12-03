---
title: Definir ferramentas personalizadas
description: Defina ferramentas personalizadas para seu servidor de ferramentas personalizadas do servidor MCP do consumidor, incluindo o esquema da ferramenta, o sinalizador autenticado, as ferramentas de exemplo e as diretrizes.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '464'
ht-degree: 0%
---

# Definir ferramentas personalizadas

Defina cada ferramenta personalizada em `actions/mcp-tool/tools.js` com um esquema e um manipulador e adicione-o à matriz `TOOLS`. Antes de começar, [crie um servidor de ferramentas personalizadas](create-server.md).

## Campos de definição de ferramenta {#fields}

| Campo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `name` | string | Sim | Nome usado por `tools/call`. |
| `title`, `description` | string | Não | Mostrado ao modelo e ao cliente de IA. Uma descrição clara ajuda o modelo a escolher a ferramenta. |
| `inputSchema` | Forma Zod raw | Não | Argumentos da ferramenta. O SDK as valida e publica o esquema como Esquema JSON. |
| `annotations` | objeto | Não | Dicas de MCP padrão, como `readOnlyHint`. |
| `authenticated` | booleano | Não (o padrão é `false`) | Quando `true`, o manipulador recebe o `{ token, clientId, scopes }` do chamador como `auth`. Consulte [O sinalizador autenticado](#authenticated). |
| `handler` | função | Sim | `({ args, auth, logger }) => CallToolResult` |

## Exemplo: chamar um back-end personalizado {#example}

A ferramenta a seguir pesquisa um atributo comercial personalizado para um SKU de produto. Substitua a chamada de back-end pela sua própria lógica.

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

Depois de adicionar a ferramenta a `TOOLS`, `tools/list` a publica neste formato:

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

## O sinalizador autenticado {#authenticated}

O campo `authenticated` controla se o manipulador recebe o contexto de autenticação do chamador:

- Quando `authenticated` é `true`, o servidor de ferramentas personalizadas passa o `{ token, clientId, scopes }` do chamador para o manipulador como `auth`.
- Quando `authenticated` for `false` ou omitido, o manipulador não receberá nenhum contexto de autenticação.
- O servidor rejeita qualquer valor não booleano ao carregar a definição.

O servidor de ferramentas personalizadas sempre publica o sinalizador em `tools/list` como `_meta.authenticated`, com um valor de `true` ou `false`. Isso informa ao Servidor MCP do consumidor quais ferramentas precisam do cabeçalho de autorização do chamador encaminhado. O MCP SDK reserva `_meta` para dados personalizados, portanto, os clientes SDK, como `client.listTools()`, mantêm o campo.

>[!IMPORTANT]
>
>Definir o sinalizador `authenticated` de uma ferramenta como `false` significa que seu manipulador não recebe o contexto de autenticação do chamador. Isso não torna a ferramenta pública: cada solicitação POST do MCP ainda requer autenticação IMS.

## Ferramentas de exemplo {#example-tools}

O arquivo `tools.js` gerado inclui dois exemplos que você pode usar como modelos e destinos de teste de fumaça:

| Ferramenta | `authenticated` | Descrição |
| --- | --- | --- |
| `currentDate` | `false` | Retorna a data e a hora atuais do relógio de Tempo de Execução, opcionalmente formatado para um fuso horário IANA, como `Europe/Bucharest`. O fuso horário padrão é UTC. |
| `whoAmI` | `true` | Retorna a ID de cliente IMS, a ID de usuário, o tipo de token e a expiração do chamador. Ele nunca retorna o token. Incluído quando os exemplos estiverem habilitados. |

## Diretrizes {#guidelines}

- Defina `authenticated: true` somente para ferramentas que precisam da identidade do chamador, como ferramentas que encaminham `auth.token` para outra API.
- Nunca registrar ou retornar `auth.token`.
- Para usar um segredo do lado do Tempo de Execução em um manipulador, adicione-o como uma entrada de ação em `app.config.yaml` e leia-o nos parâmetros de ação.

## Proteger outra ação {#protect-action}

Para aplicar a mesma proteção IMS a outra ação em seu projeto, vincule seu manipulador com a cadeia de middleware:

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

## Teste e reimplantação {#redeploy}

1. Adicione um teste de unidade para sua ferramenta em `test/`, usando os testes gerados como modelo.
1. Executar `npm test` e `npm run lint`.
1. Executar `aio app deploy`.
1. Se o servidor já estiver registrado, [atualize o registro](register.md#manage) para que o Servidor MCP do Shopper escolha as definições de ferramenta alteradas.

## Próxima etapa {#next-step}

[Registrar ferramentas personalizadas](register.md)
