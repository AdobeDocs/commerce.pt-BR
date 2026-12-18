---
title: Visão geral do servidor MCP do consumidor
description: Saiba como o Servidor MCP do consumidor permite que os assistentes de IA pesquisem seu catálogo do [!DNL Adobe Commerce], gerenciem carrinhos e façam check-out dos compradores, e quais ferramentas são compatíveis com cada implantação.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 006b1c7eca1622f6e8eb4695a8df175de262fa99
workflow-type: tm+mt
source-wordcount: '725'
ht-degree: 0%
---

# Visão geral do servidor MCP do consumidor

O Servidor MCP do Comprador [!DNL Adobe Commerce] permite que os assistentes de IA compatíveis usem ferramentas MCP (Protocolo de Contexto de Modelo) para descoberta de catálogos, gerenciamento de carrinho e finalização. Ele expõe os recursos existentes do Commerce a qualquer agente ou cliente compatível, incluindo o [[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md), de modo que o cliente não precisa chamar as APIs REST ou GraphQL subjacentes diretamente.

O Servidor MCP do Comprador oferece suporte a [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local, [!DNL Adobe Commerce as a Cloud Service] e [!DNL Adobe Commerce Optimizer].

## Como funciona {#how-it-works}

Um cliente MCP envia solicitações JSON-RPC 2.0 via HTTP para o ponto de extremidade do servidor MCP do consumidor configurado para o ambiente de destino. Os cabeçalhos de solicitação identificam o locatário e o ambiente e especificam o escopo de dados: site, armazenamento e exibição de armazenamento para [!DNL Adobe Commerce] na nuvem ou local, ou a exibição de catálogo para [!DNL Adobe Commerce as a Cloud Service with CCDM] e [!DNL Adobe Commerce Optimizer]. O servidor MCP do consumidor usa esse contexto para processar a solicitação e, em seguida:

- Responde a solicitações de descoberta de produtos de serviços da Commerce, como serviços de catálogo, pesquisa e recomendações.
- Direciona o carrinho e as solicitações de check-out para o back-end do Commerce.
- Encaminha solicitações de [ferramentas personalizadas](custom-tools/create-server.md) para o servidor [!DNL Adobe App Builder] que você registrar.

## Casos de uso {#use-cases}

Agentes compatíveis podem usar as ferramentas disponíveis para suportar esses cenários de vitrine eletrônica:

- **Localizar produtos.** Interprete a solicitação de um comprador, pesquise o catálogo e refine os resultados com filtros ou contexto de categoria.
- **Avaliar produtos.** Recupere detalhes do produto e variantes configuráveis, resuma as diferenças entre produtos e, se as recomendações estiverem configuradas, sugira produtos relacionados.
- **Gerenciar um carrinho.** Adicione produtos a um carrinho de convidado, mostre conteúdo e totais, altere quantidades e remova itens.
- **Confira como convidado** ([acesso antecipado](early-access.md)). Colete detalhes do checkout do convidado, ofereça opções de envio e pagamento e faça o pedido depois que o comprador confirmar. Consulte [Pedido de chamada para check-out de convidado](tools-reference.md#guest-checkout). Para aceitar [!DNL Google Pay], consulte [Configurar [!DNL Google Pay]](payments-integration.md).
- **Confira como um comprador conectado** ([acesso antecipado](early-access.md)). Depois que o comprador entrar usando o agente do, use o carrinho, os endereços e a conta para fazer check-out e pesquisar os pedidos. Consulte [Configurar autenticação do comprador](authentication.md).

Para obter as ferramentas e dependências por trás de cada cenário, consulte a [Referência de ferramentas](tools-reference.md).

O vídeo a seguir mostra um assistente de demonstração de compras que usa o servidor MCP do Shopper para reunir a descoberta de produtos, o gerenciamento de carrinho e a finalização em uma única conversa.

>[!VIDEO](https://video.tv.adobe.com/v/3492318?captions=por_br)

## Disponibilidade por implantação {#availability}

| Grupo de ferramentas | [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [Descoberta de produto](tools-reference.md#product-discovery) | Geralmente disponível | Geralmente disponível | Geralmente disponível |
| [Gerenciamento do carrinho](tools-reference.md#cart-management) | Geralmente disponível | Geralmente disponível | Não disponível ([!DNL Adobe Commerce Optimizer] não tem backend de transações do Commerce). Use [ferramentas personalizadas](custom-tools/create-server.md) (planejadas) criadas com base nas APIs do seu sistema de comércio de terceiros. |
| [Check-out](tools-reference.md#checkout) | [Acesso antecipado](early-access.md) | [Acesso antecipado](early-access.md) | Não disponível ([!DNL Adobe Commerce Optimizer] não tem backend de transações do Commerce). Use [ferramentas personalizadas](custom-tools/create-server.md) (planejadas) criadas com base nas APIs do seu sistema de comércio de terceiros. |
| [Ferramentas personalizadas](custom-tools/create-server.md) | [Acesso antecipado](early-access.md) | [Acesso antecipado](early-access.md) | Planejado |

A disponibilidade da ferramenta também depende da ativação de recursos e da configuração do locatário. A resposta `tools/list` ativa para sua conexão é autoritativa. Para obter recursos de acesso antecipado e como solicitar um convite, consulte [Acesso antecipado](early-access.md).

## Disponibilidade regional {#regions}

| Implantação | Regiões com suporte | Outras regiões |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | América do Norte (NA), União Europeia (UE), Austrália (AU), Reino Unido (UK), Singapura (SG), Índia (IN) e Japão (JP) | Em breve |
| [!DNL Adobe Commerce Optimizer] | América do Norte (NA), União Europeia (UE), Austrália (AU), Reino Unido (UK), Singapura (SG), Índia (IN) e Japão (JP) | Em breve |
| [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local | América do Norte (NA) | Todas as regiões fazem rota para a América do Norte |

Ferramentas de pagamento e check-out estão disponíveis para acesso antecipado apenas na América do Norte (NA), União Europeia (UE), Reino Unido (Reino Unido), Cingapura (SG) e Austrália (AU). Ainda não estão disponíveis na Índia (IN) e no Japão (JP), inclusive para acesso antecipado. Consulte [Acesso antecipado](early-access.md#regions).

## Introdução {#get-started}

Siga o caminho da implantação. Para obter os detalhes de cada etapa, consulte [Pré-requisitos](prerequisites.md).

| Implantação | Caminho |
| --- | --- |
| [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local | &#x200B;1. Conclua os [pré-requisitos](prerequisites.md).<br>2. Opcional, para check-out autenticado: [instale o módulo de habilitação de Autenticação MCP do Shopper](authentication/install-module.md) e [configure a autenticação do shopper](authentication.md).<br>3. [Conectar-se ao Servidor MCP do Shopper](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | &#x200B;1. Conclua os [pré-requisitos](prerequisites.md).<br>2. Opcional, para check-out autenticado: [configurar autenticação do comprador](authentication.md).<br>3. [Conectar-se ao Servidor MCP do Shopper](connect.md). |
| [!DNL Adobe Commerce Optimizer] | &#x200B;1. Conclua os [pré-requisitos](prerequisites.md).<br>2. [Conectar ao Servidor MCP do Shopper](connect.md).<br>3. Opcional, para check-out: crie [ferramentas personalizadas](custom-tools/create-server.md) que chamam as APIs de check-out do seu sistema de comércio de terceiros e [configure a autenticação do comprador para ferramentas personalizadas](authentication/aco-merchant.md) e [configure seu agente de IA](authentication/aco-agent.md). As ferramentas personalizadas para [!DNL Adobe Commerce Optimizer] estão planejadas. |

No [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local e no [!DNL Adobe Commerce as a Cloud Service], você também pode [criar ferramentas personalizadas](custom-tools/create-server.md) para funcionalidade específica de negócios.

## Documentação relacionada {#related}

- [Integrar o  [!DNL Adobe Brand Concierge]  ao Commerce](/help/comm-bc-integration/overview.md)
- [Configurar serviços do Commerce](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [Vitrines](/help/information-center/storefronts/overview.md)
