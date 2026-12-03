---
title: Registrar Ferramentas Personalizadas
description: Registre seu servidor de ferramentas personalizadas implantado no servidor MCP do consumidor usando o script onboard-custom-tools e, em seguida, atualize ou remova o registro.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 2%
---

# Registrar ferramentas personalizadas

Depois de [implantar o servidor de ferramentas personalizadas](create-server.md#deploy), registre o ponto de extremidade MCP no Servidor MCP do Comprador. O registro adiciona seu ponto de extremidade ao Registro do Servidor MCP do Commerce Shopper para sua instância [!DNL Adobe Commerce]. O servidor MCP do consumidor lista suas ferramentas junto com as ferramentas padrão e chama seu terminal quando um agente usa uma ferramenta personalizada.

Registre o ponto de extremidade com o script `bin/onboard-custom-tools` fornecido pela Adobe, que você executa a partir da instância do Commerce.

## Antes de começar {#before-you-begin}

- Implante o servidor de ferramentas personalizadas e anote o URL do ponto de extremidade MCP. O ponto de extremidade deve usar HTTPS em `<namespace>.adobeioruntime.net` ou `runtime.adobe.io`. O script rejeita outros hosts.
- Carregue o script `onboard-custom-tools` na pasta `bin` da pasta raiz [!DNL Adobe Commerce].
- Confirme se o Commerce Services Connector usa credenciais JWT [!DNL Adobe Commerce] (modo `Magento_JWT`). O script assina solicitações com essas credenciais. Se o conector usar credenciais de conta técnica do IMS, o script avisará que o Registro pode rejeitar a solicitação.

<!-- TBD (SME): Say where to get the onboard-custom-tools script (for example, from your Adobe Commerce representative or a repository). -->

## Registre seu endpoint {#register}

Execute estes comandos da pasta raiz [!DNL Adobe Commerce]. Substitua o URL pelo endpoint de sua própria implantação. O Registro usa a URL exata fornecida e não anexa `/mcp`.

1. Visualizar a solicitação de registro sem enviá-la:

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. Registre o endpoint:

   ```bash
   php bin/onboard-custom-tools onboard --env=production --created-by="<your-name>" \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

   Para adicionar o servidor de ferramentas personalizadas ao registro da sandbox, use `--env=sandbox`.

1. Confirme o registro e as ferramentas descobertas:

   ```bash
   php bin/onboard-custom-tools get
   ```

1. No cliente MCP, ligue para `tools/list` e confirme se suas ferramentas personalizadas aparecem.

## Gerenciar o registro {#manage}

| Tarefa | Comando |
| --- | --- |
| Atualizar definições de ferramenta após implantar alterações de ferramenta | `php bin/onboard-custom-tools refresh` |
| Exibir o registro atual e as ferramentas armazenadas | `php bin/onboard-custom-tools get` |
| Substituir o ponto de extremidade registrado | Executar `onboard` novamente com o novo `--runtime-url` |
| Remover o registro | `php bin/onboard-custom-tools delete` |

## Referência de comando {#reference}

### Comandos {#commands}

| Comando | Descrição |
| --- | --- |
| `onboard` | Registra ou substitui o URL do tempo de execução e busca suas ferramentas. Requer `--runtime-url`. |
| `refresh` | Busca definições de ferramenta atualizadas no Tempo de execução registrado. |
| `get` | Exibe o registro atual e as ferramentas armazenadas. |
| `delete` | Remove o registro. |

### Opções {#options}

| Opção | Descrição |
| --- | --- |
| `--env=production\|sandbox` | Seleciona as chaves e o Registro do Services Connector. O padrão é `magento_saas/environment`, depois `production`. |
| `--runtime-url=<url>` | URL de ponto de extremidade MCP completa usada por `onboard`. O script não anexa `/mcp`. |
| `--created-by=<text>` | Nome de autor opcional armazenado com o registro. |
| `--tenant-id=<id>` | Substitui a ID do locatário. O padrão é a ID de ambiente do Services Connector. |
| `--registry-url=<url>` | Substitui o ponto de extremidade GraphQL do Registro. |
| `--dry-run` | Exibe o ponto de extremidade, a carga e os cabeçalhos mascarados sem enviar uma solicitação. |
| `-h`, `--help` | Exibe o uso. |

### Endpoints do Registro {#registry-endpoints}

| Ambiente | endpoint do GraphQL |
| --- | --- |
| Produção | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| Sandbox | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

## Tópicos relacionados {#related}

- [Solução de problemas](../troubleshooting.md#custom-tools)
