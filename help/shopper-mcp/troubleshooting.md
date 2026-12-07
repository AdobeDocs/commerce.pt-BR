---
title: Solução de problemas do servidor MCP do consumidor
description: Resolva problemas comuns de conexão do servidor MCP do consumidor, ferramenta e servidor de ferramentas personalizadas e saiba o que enviar ao Adobe quando precisar de ajuda.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 8327f2d45cd404f4421e66a48fa8b05d74e328d4
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 0%
---

# Solução de problemas

Use essas verificações para resolver problemas comuns com conexões do Servidor MCP do consumidor e servidores de ferramentas personalizadas.

## Conexão e ferramentas {#connection}

| Sintoma | Verificações |
| --- | --- |
| Erro de autenticação ou validação de locatário | Verifique o endpoint, o ambiente ou a ID do locatário e os cabeçalhos específicos da implantação. Para [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local, confirme se a chave da API corresponde ao ambiente selecionado. |
| Falha no teste de conexão | Verifique o acesso à rede, as regras de firewall, o suporte a TLS, o caminho do endpoint, o formato da solicitação e os cabeçalhos necessários. |
| Ferramentas de pesquisa ausentes ou com falha | Confirme se [!DNL Live Search] está habilitado e se os dados do catálogo estão disponíveis. |
| Ferramenta de recomendações ausente | Confirme se [!DNL Product Recommendations] está habilitado para o locatário. |
| Produtos ou dados de armazenamento incorretos | Verifique a ID de ambiente e os códigos de exibição do site, da loja e da loja. |
| Falha na chamada de carrinho ou check-out | Confirme se a implantação é compatível com a ferramenta, se os valores de endereço ou carrinho necessários estão presentes e, quando aplicável, se `X-Magento-Admin-Endpoint` está definido. |
| **[!UICONTROL OAuth 2.0 Clients]** ou **[!UICONTROL Shopper MCP]** ausente no menu Administrador | Conceda os recursos **[!UICONTROL Agentic Commerce]** à função do usuário. As funções personalizadas não as recebem automaticamente. Consulte [Permissões de administrador](authentication.md#admin-permissions). |
| Ferramentas personalizadas ausentes em `tools/list` | Execute `php bin/onboard-custom-tools get` para confirmar o registro e `refresh` depois de implantar as alterações da ferramenta. Consulte [Registrar ferramentas personalizadas](custom-tools/register.md). |

Para obter a lista completa de cabeçalhos, consulte [Conectar-se ao Servidor MCP do Shopper](connect.md#headers).

## Servidor de ferramentas personalizadas {#custom-tools}

| Status | Significado | O que verificar |
| --- | --- | --- |
| `401` | Token de portador ausente ou malformado, ou um token inválido ou expirado | Atualização do token |
| `503` | Não foi possível alcançar o IMS | Tente novamente e verifique o status da rede ou do IMS. |
| `500` | Erro inesperado do servidor | Os logs de ação |

Para visualizar logs de ação, liste as ativações recentes e abra a que desejar. O servidor registra o motivo da rejeição de IMS no nível `info`.

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

Se você alterar `.env` ou o código da ferramenta, execute `aio app deploy` novamente.

## Entre em contato com a Adobe {#contact}

Se o problema persistir, contate o representante do [!DNL Adobe Commerce] com:

- O identificador de ambiente
- O endpoint
- A resposta do erro
- Um exemplo de solicitação limpo

Retire segredos e dados do cliente antes de enviá-los.
