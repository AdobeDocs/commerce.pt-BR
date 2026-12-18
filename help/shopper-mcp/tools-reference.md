---
title: Referência de ferramentas de servidor MCP do consumidor
description: Revise a descoberta do produto, o gerenciamento do carrinho e as ferramentas de finalização de compra que o servidor MCP do consumidor fornece, com as dependências e a ordem de chamada de cada um.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: afadc9ce864a922e23ec7931137ee6442e2d87e5
workflow-type: tm+mt
source-wordcount: '997'
ht-degree: 0%
---

# Referência de ferramentas

O servidor MCP do consumidor fornece ferramentas para descoberta de produtos, gerenciamento de carrinho, finalização e pagamentos. As ferramentas disponíveis dependem da implantação. Consulte [Disponibilidade por implantação](overview.md#availability). A resposta `tools/list` ativa para sua conexão é autoritativa.

## Descoberta de produto {#product-discovery}

| Ferramenta | Finalidade | Dependência ou observação |
| --- | --- | --- |
| `product_search` | Pesquise produtos usando uma frase, filtros, classificação e paginação. | Requer [!DNL Live Search] em [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local. |
| `searchable_attributes` | Códigos de atributos de lista disponíveis para filtragem e classificação. | Requer [!DNL Live Search] em [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local. Use esses códigos de atributo em filtros de pesquisa. |
| `product_facets` | Retorna valores de filtro e contagens disponíveis para um contexto de pesquisa. | Requer [!DNL Live Search] em [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local. |
| `search_categories` | Localizar categorias candidatas para uma frase. | Requer [!DNL Live Search] em [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local. |
| `product_data` | Recupere os detalhes do produto pelo SKU exato. | Os dados do catálogo devem estar disponíveis. Procure primeiro se precisar encontrar o SKU. |
| `product_variants` | Recuperar combinações de variantes e opções de um produto configurável. | Os dados do catálogo devem estar disponíveis. |
| `categories_data` | Recupere uma categoria e até três níveis de descendentes por ID de categoria. | Usa dados de categoria do Commerce. |
| `product_recommendations` | Recupere as unidades de recomendação para um produto e contexto de página. | Requer [!DNL Product Recommendations] em [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local. |

## Gerenciamento de carrinho {#cart-management}

As ferramentas do carrinho que atuam no carrinho do comprador conectado exigem autenticação do comprador. Os fluxos do carrinho de convidado não exigem autenticação.

Para locatários com um cliente OAuth 2.0 no Registro MCP, envie `X-Agent-ID`, `X-Agent-Key` e `X-Session-Id` e o MCP obterá o token. Veja a [lista completa](./authentication/aco-agent.md#headers) dos cabeçalhos necessários. O MCP pode retornar:

- `auth_required`: abrir `authorizationUrl` e tentar novamente depois que o webhook confirmar o logon
- `session_id_required`
- `agent_auth_required`
- `auth_unavailable`

| Ferramenta | Finalidade | Dependência ou observação |
| --- | --- | --- |
| `add_to_cart` | Crie um carrinho de convidado, se necessário, e adicione produtos. | Salve a ID do carrinho retornada para operações posteriores. |
| `get_cart` | Recuperar conteúdo do carrinho, detalhes do item e totais. | Exige a ID do carrinho. |
| `remove_from_cart` | Remova um item do carrinho pelo item UID. | Exige a ID do carrinho e o item UID. |
| `update_cart_items` | Alterar quantidades de itens de carrinho existentes. Uma quantidade de `0` remove o item. | Requer o token do comprador. |
| `merge_guest_cart` | Mova um carrinho de convidado para o carrinho do comprador depois que ele fizer logon. Se o carrinho ativo do comprador estiver vazio, o carrinho de convidado será atribuído ao comprador e manterá seu estado de check-out (merge_strategy: &quot;assigned&quot;); caso contrário, os itens de convidado serão mesclados no carrinho do comprador e o carrinho de convidado será desativado (merge_strategy: &quot;merge&quot;). | Requer o token do comprador. |

## Check-out e pagamento {#checkout}

Ferramentas de check-out e pagamento estão disponíveis para [acesso antecipado](early-access.md) somente na América do Norte (NA), União Europeia (UE), Reino Unido (Reino Unido), Cingapura (SG) e Austrália (AU). Eles ainda não estão disponíveis na Índia (IN) e no Japão (JP). Consulte [Disponibilidade regional](early-access.md#regions).

| Ferramenta | Finalidade | Dependência ou observação |
| --- | --- | --- |
| `set_guest_email` | Defina o endereço de email em um carrinho de convidado. | Usado para check-out do convidado. |
| `set_shipping_address` | Defina o endereço de entrega do carrinho. | Obrigatório antes de recuperar os métodos de envio. |
| `get_available_shipping_methods` | Recuperar métodos de envio para o carrinho. | Defina primeiro o endereço de entrega. |
| `set_shipping_method` | Select um método de envio. | Use um método retornado por `get_available_shipping_methods`. |
| `set_billing_address` | Defina o endereço de cobrança ou indique que ele corresponde ao endereço de entrega. | Obrigatório antes de recuperar métodos de pagamento e colocar um pedido. |
| `get_available_payment_methods` | Recuperar métodos de pagamento disponíveis para o carrinho. | Defina o endereço de cobrança primeiro. |
| `get_payment_configuration` | Liste os métodos de pagamento [[!DNL Payment Services]](/help/payment-services/guide-overview.md) habilitados para uma localização de vitrine eletrônica, como check-out ou carrinho. Somente leitura. Não precisa de um carrinho. | Requer [!DNL Payment Services]. Chame antes de `create_payment_order` para confirmar se um método de wallet está habilitado. Se a resposta incluir um valor `capability`, o método não será habilitado para esse local. |
| `create_payment_order` | Crie uma ordem [!DNL Payment Services] ([!DNL PayPal]) para o carrinho. | Requer [!DNL Payment Services]. Chame antes de `set_payment_method` para qualquer método de wallet ([!DNL Google Pay], [!DNL Apple Pay] ou [!DNL PayPal] Botões Inteligentes). Not idempotent: cada chamada cria uma nova ordem [!DNL PayPal], portanto, não tente novamente após um tempo limite ou erro até que você confirme que a chamada anterior falhou. |
| `set_payment_method` | Select um método de pagamento. | Use um método configurado para a loja do Commerce. Para um método de carteira [!DNL Payment Services], passe o `mp_order_id` e `id` retornado por `create_payment_order`. |
| `get_payment_order` | Recupere o status de uma ordem [!DNL Payment Services] ([!DNL PayPal]). Somente leitura. | Requer [!DNL Payment Services]. Confirme se o status é `APPROVED` antes de chamar `place_order`. Se o status ainda for `CREATED`, o comprador não confirmou o pagamento e `place_order` falha. |
| `place_order` | Envie o carrinho como um pedido. | Irreversível. Requer itens de carrinho, um endereço de faturamento e um método de pagamento. A menos que o carrinho seja virtual, também exige um endereço e um método de envio. |
| `guest_order` | Recupere os detalhes do pedido do convidado por número do pedido, email e sobrenome do faturamento. | Os detalhes devem corresponder ao pedido. |
| `guest_order_by_token` | Recupere os detalhes do pedido do convidado pelo token do pedido que `place_order` retorna. | Use-o em vez de `guest_order` quando tiver o token. Funciona em todas as versões do Commerce, enquanto os campos de pesquisa de que `guest_order` precisa são diferentes entre as versões. |
| `customer_orders` | Recupere os pedidos do cliente conectado, os mais recentes primeiro ou os detalhes completos de um pedido por número de pedido. | Requer o token do comprador. Use-o em vez de `guest_order` para clientes registrados, pois as pesquisas de pedidos de convidados não retornam seus pedidos. Retorna ordens somente da exibição de armazenamento conectado. |

<!-- TBD (SME): The place_order response example shows only order_number and order_date. Confirm that place_order returns the order token used by guest_order_by_token. Also confirm whether create_payment_order requires the shopper token for guest carts (the source says both "requires the shopper token" and "auth_token can be empty for guest carts"). -->

As ferramentas de pagamento selecionam um método de pagamento já configurado para a loja da Commerce. [!DNL Payment Services] métodos de wallet usam ferramentas adicionais. Consulte [Configurar [!DNL Google Pay]](payments-integration.md) e [Pedido de chamada para pagamentos com carteira de Serviços de Pagamento](#wallet-payments). Para outras integrações do processador de pagamento, contate o representante do [!DNL Adobe Commerce].

### Pedido de chamada para check-out de convidado {#guest-checkout}

1. Defina o email do convidado com `set_guest_email`.
1. Defina o endereço de entrega com `set_shipping_address`.
1. Recupere os métodos de envio com `get_available_shipping_methods` e selecione um com `set_shipping_method`.
1. Defina o endereço de cobrança com `set_billing_address`.
1. Recupere os métodos de pagamento com `get_available_payment_methods` e selecione um com `set_payment_method`.
1. Revise o carrinho com o comprador e obtenha a confirmação dele.
1. Enviar o pedido com `place_order`.

>[!CAUTION]
>
>`place_order` é irreversível. Sempre obtenha a confirmação do comprador antes de chamá-lo.

### Pedido de chamada para [!DNL Payment Services] pagamentos em carteira {#wallet-payments}

Para os Botões Inteligentes [!DNL Google Pay], [!DNL Apple Pay] e [!DNL PayPal], substitua a etapa 5 da [ordem de chamada de check-out de convidado](#guest-checkout) por estas etapas:

1. Confirme se o método de carteira está habilitado com `get_payment_configuration`.
1. Crie um pedido [!DNL Payment Services] com `create_payment_order` e salve os `id` e `mp_order_id` retornados.
1. Peça ao comprador que confirme o pagamento na carteira.
1. Defina o método de pagamento com `set_payment_method`. Passar `mp_order_id` como `payments_order_id` e `id` como `paypal_order_id`.
1. Confirme se o status do pedido é `APPROVED` com `get_payment_order`.

Em seguida, analise o carrinho com o comprador e envie o pedido com `place_order`.

Para obter um fluxo [!DNL Google Pay] completo, incluindo as chamadas [!DNL PayPal] feitas pelo aplicativo e o código de exemplo, consulte [Configurar [!DNL Google Pay]](payments-integration.md).

<!-- TBD (SME): Confirm whether the shopper confirms the payment in the wallet before or after set_payment_method. -->

## Ferramentas personalizadas {#custom-tools}

As ferramentas personalizadas registradas aparecem no `tools/list` junto com as ferramentas padrão. Consulte [Criar um servidor de ferramentas personalizadas](custom-tools/create-server.md).
