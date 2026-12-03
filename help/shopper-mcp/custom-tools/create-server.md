---
title: Criar um servidor de ferramentas personalizado
description: Gere, configure, teste e implante um servidor MCP autenticado pelo IMS para ferramentas personalizadas do Servidor MCP do Shopper com o modelo [!DNL Adobe App Builder].
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 62592cc7a81ed0c52f9b675f069a1401e60645d6
workflow-type: tm+mt
source-wordcount: '822'
ht-degree: 0%
---

# Criar um servidor de ferramentas personalizadas

As ferramentas personalizadas adicionam funcionalidade específica comercial ao Servidor MCP do Shopper quando suas necessidades vão além das [ferramentas padrão](../tools-reference.md). Você as compila em seu próprio servidor MCP em [!DNL Adobe App Builder], implanta em [!DNL Adobe I/O Runtime] e depois [registra](register.md) para que o Servidor MCP do Comprador liste suas ferramentas junto com as suas próprias.

Esta página orienta você na geração do servidor a partir do modelo [!DNL Adobe App Builder], configuração da autenticação e implantação com as ferramentas de exemplo. Para adicionar suas próprias ferramentas, consulte [Definir ferramentas personalizadas](define-tools.md).

O suporte às ferramentas personalizadas está no [acesso antecipado](../early-access.md) para [!DNL Adobe Commerce] na infraestrutura de nuvem e no local e [!DNL Adobe Commerce as a Cloud Service]. Suporte para [!DNL Adobe Commerce Optimizer] planejado.

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## O que o modelo oferece {#template}

O modelo está disponível no catálogo de modelos [!DNL Adobe App Builder] como `@adobe/generator-app-commerce-merchandising-mcp-custom-tools`. Ele fornece:

- Um aplicativo [!DNL Adobe App Builder] com uma ação de Tempo de Execução, `mcp-tool`, que usa HTTP de Fluxo sem estado para MCP. Ele retorna respostas JSON e não usa sessões.
- Validação do token [!DNL Adobe Identity Management Services] (IMS) em cada solicitação.
- Um auxiliar `defineTool()` para declarar ferramentas com um esquema de entrada Zod e um manipulador, além de duas ferramentas de exemplo.
- Testes de unidade, configuração de fiapos e um teste completo de fumaça para o endpoint implantado.

## Pré-requisitos {#prerequisites}

- Sua organização está conectada ao Servidor MCP do Comprador e tem acesso antecipado a ferramentas personalizadas. As ferramentas personalizadas estendem uma conexão existente. Eles não fornecem acesso ao servidor MCP do consumidor. Consulte [Acesso antecipado](../early-access.md#request).
- Os dados do catálogo estão disponíveis por meio de [!DNL Catalog Service] ou do [módulo de habilitação do Catálogo MCP do Comprador](../install-enablement-module.md).
- O [!DNL Node.js] 22 ou posterior está instalado.
- Você tem o [!DNL Adobe I/O CLI] (`aio`), um projeto [!DNL Adobe Developer Console] com acesso [!DNL Adobe App Builder] e um espaço de trabalho de Tempo de Execução (Preparo ou Produção).
- Opcional: um cliente compatível com MCP para teste, como cURL, [!DNL MCP Inspector], [!DNL Cursor] ou [!DNL Claude Desktop].

Para obter informações gerais, consulte a [[!DNL Adobe App Builder] visão geral](https://developer.adobe.com/app-builder/docs/intro_and_overview/) e o [guia de introdução](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro).

## Criar o projeto {#create-project}

1. Faça logon e crie uma pasta de projeto:

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. Inicialize o aplicativo a partir do modelo:

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. Responda aos prompts do gerador.

   O nome do projeto (`--project-name`, padrão `commerce-merchandising-mcp`) deve conter de 1 a 64 letras minúsculas, dígitos ou hifens e deve começar com uma letra ou dígito.

1. Instale dependências, crie seu arquivo de ambiente local e vincule o projeto ao seu espaço de trabalho de Tempo de Execução:

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### Gerar um projeto independente {#standalone}

Para gerar um projeto sem `aio app init`, instale o pacote e o [Yeoman](https://yeoman.io/learning/){target="_blank"} e execute o gerador:

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

A opção `--skip-prompt` usa os valores fornecidos em vez de solicitar.

### Adicionar o modelo a um projeto existente {#existing-project}

Você também pode adicionar o modelo a um projeto [!DNL Adobe App Builder] existente. O modelo adiciona a ação `mcp-tool`runtime, que lida com solicitações MCP e serve como ponto de extremidade do servidor. Ele mescla as dependências necessárias no projeto e preserva as ações e configurações existentes. Se uma ação chamada `mcp-tool` já existir, o gerador pára em vez de substituí-lo. O gerador também oferece suporte às opções [!DNL Adobe App Builder] action-folder, config-path e full-key-to-manifest.


## Revisar os arquivos gerados {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

O diretório `actions/mcp-tool/` contém:

| Arquivo | Responsabilidade |
| --- | --- |
| `index.js` | Roteamento HTTP, conversão de I/O Runtime para Solicitação/Resposta da Web e a cadeia de middleware |
| `server.js` | `createMcpServer()`, que registra ferramentas |
| `tools.js` | Definições de ferramenta (`defineTool()`) e `registerTools()` |

### Como o servidor lida com solicitações {#server-behavior}

O servidor usa o SDK TypeScript MCP oficial (`McpServer` com `WebStandardStreamableHTTPServerTransport`). Ele não tem estado: cada solicitação cria um novo servidor e transporte, as respostas são sempre JSON e o servidor não usa fluxos ou sessões SSE. A ação é implantada com `raw-http: true`, portanto, o corpo da solicitação atinge o transporte inalterado.

| Método | Comportamento | Autenticação |
| --- | --- | --- |
| `POST` | Manipula uma mensagem JSON-RPC MCP ou um lote por meio do SDK. | Token IMS necessário |
| `GET` | Retorna uma verificação de integridade, como `{ "status": "healthy", ... }`. Uma solicitação com `Accept: text/event-stream` retorna `405`. | Nenhum |
| `OPTIONS` | Manipula uma solicitação de comprovação do CORS e retorna `204`. | Nenhum |
| `DELETE` | Retorna `200`. Não há sessão para terminar. | Token IMS necessário |

Como o servidor não tem estado, não dependa do estado na memória entre as chamadas.

## Configurar autenticação {#authentication}

Toda solicitação `POST` de MCP deve incluir um cabeçalho `Authorization` com um token de acesso IMS. Somente a verificação de integridade `GET` e a solicitação de comprovação `OPTIONS` são públicas.

Defina o ambiente IMS em `.env`:

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

O servidor armazena em cache os resultados de validação do token por até 5 minutos. Ele ainda pode aceitar um token revogado enquanto seu resultado de validação estiver armazenado em cache. O servidor sempre rejeita tokens expirados.

## Testar localmente {#test}

Execute os testes de unidade e a tremulação:

```bash
npm test
npm run lint
```

O `npm test` executa os testes de unidade de middleware e ação e grava a cobertura de `actions/` para `coverage/` em resumo de texto e formatos LCOV. `npm run lint` executa ESLint.

Como opção, execute a ação localmente:

```bash
aio app dev
```

Com `aio app dev`, as ações são executadas localmente em `localhost:9080` por padrão. Com o `aio app run`, as ações são implantadas e veiculadas a partir do [!DNL Adobe I/O Runtime] enquanto a interface do usuário é executada localmente. Para obter detalhes, consulte [aio app dev vs. aio app run](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run) e [depuração in [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging).

## Implantar {#deploy}

Crie e implante o aplicativo:

```bash
aio app build
aio app deploy
```

`aio app deploy` implanta todas as ações em [!DNL Adobe I/O Runtime] e qualquer arquivo estático no CDN. A saída lista o URL da ação da Web, que é o seu ponto de acesso MCP:

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

Salve este URL. Você precisa [registrar seu servidor](register.md).

Para remover a implantação mais tarde, execute `aio app undeploy`.

## Próxima etapa {#next-step}

[Definir ferramentas personalizadas](define-tools.md)

## Referências {#references}

- [Origem do modelo](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [SDK do TypeScript do protocolo de contexto do modelo](https://github.com/modelcontextprotocol/typescript-sdk)
