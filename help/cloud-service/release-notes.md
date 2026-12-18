---
title: Notas de versão do [!DNL Adobe Commerce as a Cloud Service]
description: Saiba mais sobre todos os recursos e melhorias mais recentes do [!DNL Adobe Commerce as a Cloud Service].
feature-set: Commerce
feature: App Builder, GraphQL, Integration, Saas
role: Admin, Developer, User, Leader
level: Beginner
badgeSaas: label="Somente SaaS" type="Positive" url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplicável somente a projetos do Adobe Commerce as a Cloud Service e do Adobe Commerce Optimizer (infraestrutura SaaS gerenciada pela Adobe)."
exl-id: cf06dec6-8d6b-413e-9977-df88373c188e
nudge: true
autotag-review: '2026-06-18T16:04:15.842Z'
last-update: 2026-08-07T00:00:00.000Z
TQID: 'https://experienceleague.adobe.com/MmwdYWe5Et9m0BvtrVYNK2jiJ3fZBnUe2K6xMdIbMUk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: b0a506bd392994328eb77988beb49add93df482c
workflow-type: tm+mt
source-wordcount: '12686'
ht-degree: 0%
---
# Notas de versão

As notas de versão a seguir contêm atualizações para [!DNL Adobe Commerce as a Cloud Service].

>[!NOTE]
>
>Se você estiver usando o Adobe Commerce no local ou o Adobe Commerce na infraestrutura em nuvem, consulte as [notas de versão do Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/release/notes/overview).

## Alterações na interface do administrador

O Administrador do [!DNL Adobe Commerce as a Cloud Service] agora funciona como os outros produtos da Adobe que você já usa, com a mesma navegação superior, alternador de produto e alternador de organização. Faça logon uma vez para mover facilmente entre produtos e instâncias do Commerce, sem logons separados para o Commerce Cloud Manager e cada instância. Um alternador de instâncias e uma navegação pesquisável do Commerce ajudam a chegar onde é necessário e a ser mais rápido.

Cada experiência de administrador tem seu próprio URL. Os links de instância no Commerce Cloud Manager abrem a nova experiência de Administrador do Commerce por padrão, usando **[!UICONTROL Admin URL (Unified Shell UI)]**. A interface clássica permanece compatível, portanto, você pode continuar usando fluxos de trabalho familiares enquanto se adapta à nova experiência. Para usar a interface clássica, abra o painel de detalhes da instância e selecione **[!UICONTROL Admin URL (Classic UI)]**. Os URLs de administrador e marcadores existentes continuam a abrir a interface clássica.

Saiba mais em [Administrador do Commerce na Experiência unificada da Adobe](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/start/admin/admin-unified-experience).

## Janeiro de 2027 - versão #1 {#latest}

[!BADGE Sandbox]{type=Caution tooltip="Os itens listados estão disponíveis atualmente apenas em ambientes de sandbox. A Adobe disponibiliza novas versões em ambientes de sandbox primeiro para fornecer tempo para testar alterações futuras antes que a versão esteja disponível em ambientes de produção."}

<!-- [!BADGE Production]{type=Neutral tooltip="The items listed are currently available in Production environments."} -->

Os itens a seguir foram lançados para ambientes de sandbox em 5 de janeiro de 2027.

>[!BEGINSHADEBOX]


### Adicione suas próprias chaves públicas para exibições de catálogo privado

A nova página **[!UICONTROL Public Access Keys]** permite que você adicione sua própria chave pública e a atribua a uma exibição de catálogo, para que possa usar um par de chaves RSA gerado e gerenciado fora do Commerce para acessar [exibições de catálogo privado](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/setup/restricted-access-keys). <!-- COMOPT-2946 -->

### Permitir produtos indisponíveis nas listas de desejos

A nova configuração **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** permite que os compradores salvem produtos indisponíveis em suas listas de desejos sem mostrar produtos indisponíveis em outro lugar na loja. <!-- ACCS-2409 -->

Para habilitar esta configuração, navegue até [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Wish List] > [!UICONTROL General Options] e defina **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** como **Sim**.

### Cancelar itens de pedido selecionados da loja

A nova mutação do GraphQL `cancelOrderItems` permite que os clientes conectados cancelem os itens selecionados por conta própria: <!-- ACCS-2447 -->

Esta mutação requer que você habilite o [cancelamento de pedido](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/shopper-tools/cancel-allow) para o armazenamento.

### Criar faturas não pagas e registrar pagamentos externos

Agora você pode criar uma fatura com o status **Pendente** sem capturar o pagamento e, em seguida, registrar o pagamento depois de recebê-la fora da Commerce. <!-- ACCS-2227 -->

* Para criar uma fatura não paga, defina `deferred_payment` como `true` em uma solicitação `POST /V1/order/:orderId/invoice`. Esta configuração substitui `capture: true`.

  ```json
  {
    "capture": true,
    "arguments": {
      "extension_attributes": {
        "deferred_payment": true
      }
    }
  }
  ```

* Depois de coletar o pagamento, envie uma solicitação `POST /V1/invoices/:invoiceId/capture` sem um valor. O Commerce registra o pagamento para o valor total da fatura e atualiza a fatura, o pedido e os totais de pagamento sem entrar em contato com um provedor de serviço de pagamento.

### Identifique o usuário administrador para eventos de ordem

As assinaturas de evento agora podem incluir o nome de usuário e email do usuário Administrador que fez uma alteração. Use `context_admin_user.get_username` e `context_admin_user.get_email` como fontes de [campo de contexto](https://developer.adobe.com/commerce/extensibility/events/context-fields), por exemplo, em assinaturas `observer.sales_order_save_after` e `observer.sales_order_status_history_save_after`. <!-- ACCS-1889 -->

### Recuperar cadeias de edição de pedidos por meio do GraphQL

A consulta do GraphQL `customer.order_chains` retorna as cadeias de edição de pedidos de um cliente. Uma cadeia é um pedido original e cada pedido editado a partir dele. <!-- ACCS-2226 -->

`OrderChain` contém o seguinte:

* `anchor_number`, `order_count` e `order_numbers` identificam a ordem original e listam as ordens na cadeia.
* `items` consolida os itens de linha em cada ordem na cadeia, com as quantidades solicitadas, faturadas, remetidas e reembolsadas. <!-- ACCS-2248 -->
* `current_order_number` e `current_order` retornam a ordem mais recente na cadeia, `original_order` retorna a ordem original e `orders` retorna cada ordem na cadeia, a mais antiga primeiro. <!-- ACCS-2318 -->
* `totals` retorna os totais de vendas agregados em cada ordem na cadeia. <!-- ACCS-2226 -->

Para usuários da empresa B2B, `order_chains` e `chain_totals` seguem as mesmas regras de visibilidade de ordem da empresa que a consulta `customer.orders`. <!-- ACCS-2318, ACCS-2362 -->

>[!IMPORTANT]
>
>Esse recurso está desativado por padrão. Para ativá-lo, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

### Salvar o Outro motivo de devolução por meio do REST

Os pontos de extremidade REST `POST /V1/returns` e `PUT /V1/returns/:id` agora aceitam e retornam `reason_other` em itens de retorno. Este campo armazena o texto que explica o retorno quando o motivo do item é **Outro**. <!-- ACCS-2348 -->

### Envie os compradores para a página de logon correta dos agentes de IA

O [!DNL Commerce Shopper MCP Server] agora recebe a URL de entrada de cada exibição de loja, portanto, os agentes de IA enviam os compradores para a página de entrada do site onde sua conta existe. Consulte [Definir as configurações da vitrine eletrônica](/help/shopper-mcp/authentication.md#storefront-settings). <!-- AGENTCOM-2780 -->

### Definir quantidades definidas pelo usuário para as opções de conjunto de caixas de seleção e de seleção múltipla

No [!DNL Commerce Admin], agora você pode selecionar **[!UICONTROL User Defined]** para seleções nas opções de conjunto **[!UICONTROL Checkbox]** e **[!UICONTROL Multiple Select]**. Os compradores podem então definir a quantidade de cada produto selecionado quando adicionam o pacote ao carrinho com a mutação do GraphQL `addProductsToCart`. <!-- ACCS-2500 -->

>[!IMPORTANT]
>
>Esse recurso está desativado por padrão. Para ativá-lo, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

### Mostrar atributos personalizados do memorando de crédito em grades de administração

[!DNL Admin UI SDK] aplicativos agora podem usar [colunas da grade de atributo personalizado do memorando de crédito](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/extension-points/v2/credit-memo/custom-attribute-grid-columns) para mostrar atributos personalizados do memorando de crédito na grade do memorando de crédito. <!-- ACCS-2157 -->

A filtragem dessas colunas requer a filtragem de atributos personalizados de memorando de crédito, que está desabilitada por padrão. Para ativá-lo, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

### Assinar eventos de assinatura do informativo

Agora você pode assinar o evento `observer.newsletter_subscriber_save_after` para receber alterações de assinante do boletim informativo. A carga do evento inclui `subscriber_id`, `store_id`, `customer_id`, `subscriber_email`, `subscriber_status` e `change_status_at`. <!-- ACCS-2186 -->

Os valores confidenciais nas cargas do evento, como senhas e tokens, são [mascarados](https://developer.adobe.com/commerce/extensibility/events/module-development#mask-sensitive-data-in-event-payloads) da mesma forma que em [!DNL Adobe Commerce] na infraestrutura de nuvem e no local.

### Alternar a moeda do carrinho para pedidos de Admin

O novo ponto de extremidade REST do Administrador `PUT /V1/carts/:cartId/currency` alterna um carrinho para outra moeda permitida para seu armazenamento, como o seletor de moeda na página de Administrador **[!UICONTROL Create New Order]**. <!-- ACCS-2316 -->

```json
{
  "currencyCode": "EUR"
}
```

### Atualizar atributos personalizados do item da ordem

O novo ponto de extremidade REST `POST /V1/orders/items/:itemId/customAttributes` adiciona, atualiza ou remove atributos personalizados de um item de pedido existente. <!-- ACCS-2304 -->

* Enviar os atributos em uma matriz `customAttributes`. Os atributos são correspondidos por `attribute_code`, e os atributos que não estão na solicitação são mantidos.
* Envie um valor vazio para remover um atributo.

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* O tipo de GraphQL `ProductReview` agora inclui `product_sku`, `product_name` e `product_url_key`. <!-- ACCS-2291 -->

* As mutações do GraphQL `subscribeProductAlertStock` e `subscribeProductAlertPrice` agora retornam um erro quando os alertas de preço ou de back-in-stock estão desabilitados para o armazenamento. <!-- ACCS-2450 -->

* Melhora no desempenho das consultas de pedidos do GraphQL, como `customer.orders` e `guestOrder`, que retornam muitos pedidos ou itens. <!-- ACCS-2531 -->

* Correção de um problema ao salvar nomes de exibição de site, loja e loja que contêm caracteres especiais. <!-- ACCS-2558 -->

* Adicionar um produto ao carrinho por meio da REST API agora falha quando o produto não está atribuído a nenhum site.

* Correção de um problema em que a alteração da categoria raiz de um armazenamento retornava um erro. <!-- PR #2196 (no ticket) -->

* Correção de um problema em que não era possível salvar um produto de pacote com muitas opções e seleções. <!-- ACCS-2553 -->

* Correção de um problema em que a exclusão de um produto configurável poderia deixar carrinhos com itens ocultos e quantidades e totais incorretos, bloqueando o check-out. <!-- ACCS-2585, AC-20513 -->

* Foi aprimorada a exclusão de um produto que está em cotações negociáveis. <!-- ACCS-2585, AC-20514 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Dezembro de 2026 - versão #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 8 de dezembro de 2026.

>[!BEGINSHADEBOX]

### Anexar arquivos do PDF a emails personalizados

O ponto de extremidade REST [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email#attach-files-to-an-email) agora aceita uma matriz `attachments` opcional, que permite enviar arquivos, como um rótulo de retorno, com um email. <!-- ACCS-2224 -->

1. Carregar o arquivo com os [pontos de extremidade de carregamento pré-assinados](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads), definindo `mediaResourceType` como `CUSTOM_EMAIL_ATTACHMENT`.
1. Envie a `key` retornada pelo carregamento na matriz `attachments`, com uma `filename` opcional para mostrar ao destinatário.

### Cancelar itens de pedido selecionados

O novo ponto de extremidade REST [`POST /V1/orders/:orderId/cancel-items`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#cancel-selected-order-items) cancela os itens de pedido selecionados sem afetar o restante do pedido. <!-- ACCS-2379, ACCS-2380 -->

O cancelamento de itens selecionados não anula pagamentos nem aciona webhooks de cancelamento de ordem inteira.

### Identificar itens de carrinho não salvos em webhooks

Os webhooks fora do processo [cobrador de totais](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/totals-collector-development-considerations#identify-cart-items) e [cobrança de impostos](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/tax-use-cases#identify-cart-items) agora usam as chaves de linha do carrinho adicionadas em [Webhooks do Adobe Commerce 1.23.0](https://developer.adobe.com/commerce/extensibility/webhooks/release-notes), para que os aplicativos possam trabalhar com itens do carrinho antes de serem salvos:

* As cargas de webhook do coletor de totais (descontos, taxas personalizadas e preços de item) incluem os `line_key` e `parent_line_key` de cada item do carrinho.
* As linhas de produto em `oopQuote.items` da carga do webhook de cobrança de imposto incluem `line_key` do item de carrinho correspondente. <!-- CEXT-7102, ACCS-2275 -->
* Em preço de item e respostas de desconto, consulte um item não salvo por seu `line_key`. Use `line_key` em vez de `item_id` em uma entrada `price_updates` ou chaves de linha de lista em `discount_item_id_array`.
* Os itens do carrinho nas cargas de webhook coletor de totais fora de processo agora incluem `is_virtual`, que inclui itens que não foram salvos. <!-- ACCS-2383 -->

### Marcar taxas de remessa como indisponíveis

Uma resposta de webhook `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` agora pode incluir um `error_message` para uma taxa. A vitrine mostra a operadora com a mensagem e `available: false`. As outras tarifas da operadora permanecem disponíveis. Para ocultar uma taxa sem uma mensagem, continue usando `remove: true`. <!-- ACCS-2359 -->

### Reembolso de pagamentos fora do processo online

Os métodos de pagamento fora do processo agora podem mostrar o botão **[!UICONTROL Refund Online]** quando você cria um aviso de crédito de uma fatura. Para mostrá-lo para um método de pagamento, adicione `{"key": "allow_online_refunds", "value": "true"}` ao `custom_config` do método de pagamento. <!-- ACCS-2200 -->

O novo webhook `plugin.magento.out_of_process_payment_methods.api.refund_request.execute` síncrono envia detalhes de reembolso para o aplicativo de pagamento antes que o Commerce salve o memorando de crédito, incluindo se o reembolso está online ou offline. Seu aplicativo pode rejeitar o reembolso ou retornar um `comment` que a Commerce adiciona ao memorando de crédito como um comentário interno. Consulte [Reembolsos de pagamento fora do processo](https://developer.adobe.com/commerce/extensibility/webhooks/use-cases/oope-refunds).

### Recuperar produtos comparados para criação de ordem de Administrador

Os novos [pontos de extremidade REST do administrador](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-compare-lists) retornam os produtos comparados de um cliente, para que uma página Criar Pedido personalizada criada com o [!DNL Admin UI SDK] possa adicioná-los ao carrinho.

* `GET /V1/customers/:customerId/compare-list/items` retorna os produtos na lista de comparação do cliente. <!-- ACCS-2331 -->

* `GET /V1/customers/:customerId/recently-compared/items` retorna os produtos comparados recentemente pelo cliente. <!-- ACCS-2332 -->

As mutações do GraphQL `createCompareList`, `addProductsToCompareList` e `assignCompareListToCustomer` agora registram produtos comparados recentemente para clientes conectados, de modo que esses produtos também aparecem no Pedido de criação de administrador. <!-- ACCS-2333 -->

Este recurso exige que você [habilite os relatórios](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/config/general/reports). Navegue até [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL General] > [!UICONTROL Reports] > [!UICONTROL General Options] e verifique as seguintes configurações:

* Configurar **[!UICONTROL Enable Reports]** para **[!UICONTROL Yes]**
* Configurar **[!UICONTROL Enable "Add Product To Compare List" Report]** para **[!UICONTROL Yes]**

### Definir datas de expiração para cupons individuais

As regras de preço do carrinho que usam um cupom específico agora podem definir uma [data de expiração para cada código de cupom](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#coupon-expiration-dates). <!-- CCSAAS-5883 -->

Para usar datas de expiração de cupom, ative **[!UICONTROL Use individual coupon expiration dates]** na regra de preço do carrinho. Esta opção está disponível para [!UICONTROL Specific Coupon] regras que não geram automaticamente códigos de cupom.

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* A API REST do Endereço da Empresa agora retorna `is_default` em `GET` respostas e a aceita quando você cria ou atualiza um endereço. <!-- USF-4552 -->

* A mutação do GraphQL `addProductsToRequisitionList` agora confirma que a lista de requisições pertence ao cliente antes de adicionar produtos. <!-- CCSAAS-5854 -->

* Correção de um problema em que a API REST da empresa B2B truncava nomes de empresas e endereços de rua ao retornar uma resposta bem-sucedida. Os nomes das empresas agora aceitam até 255 caracteres. <!-- CCSAAS-5581 -->

* Correção de um problema em que mover uma categoria por meio da API REST retornava com êxito, mas não colocava a categoria na posição correta. <!-- ACCS-2203 -->

* Correção de um problema em que erros de validação de endereço, incluindo erros retornados por webhooks de validação de endereço, eram substituídos por uma mensagem genérica &quot;Falha ao salvar endereço&quot;. <!-- CEXT-7068 -->

* Correção de um problema em que `company.addresses.items.custom_attributes` retornava uma matriz vazia nas respostas do GraphQL. <!-- USF-4541 -->

* Correção de um problema em que a função Usuário padrão para empresas recém-criadas não incluía permissão para exibir endereços de empresas. <!-- USF-4556 -->

* Correção de um problema em que os clientes não podiam entrar após um usuário administrador terminar uma sessão de compra assistida pelo vendedor. <!-- USF-4160 -->

* Correção de um problema em que os links de produtos em emails de alertas de preço e de backin-stock podiam usar a URL errada. <!-- ACCS-2347 -->

* Correção de um problema em que a edição ou exclusão de um webhook no [!DNL Commerce Admin] poderia falhar. <!-- CEXT-6965 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Dezembro de 2026 - versão #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 2 de dezembro de 2026.

>[!BEGINSHADEBOX]

### Enviar cópias de emails personalizados

O ponto de extremidade REST [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) agora aceita matrizes `ccEmails` e `bccEmails` opcionais para enviar cópias de um email para destinatários adicionais. <!-- ACCS-2225 -->

### Indicar origens de inventário por meio do REST

Os novos pontos de extremidade REST do administrador a seguir fornecem [indicação de origem](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/inventory-source-nomination) e recursos de disponibilidade: <!-- ACCS-1884 -->

* `GET /V1/carts/:cartId/nominated-sources` e `PUT /V1/carts/:cartId/nominated-sources` leem e definem a origem do inventário indicada para cada item do carrinho.
* `GET /V1/inventory/source-availability` retorna a disponibilidade por origem para um armazenamento.
* `GET /V1/inventory/stock-availability` retorna a quantidade vendável em nível de estoque para uma loja.

### Redefinir preços de itens do carrinho personalizado

Agora você pode remover um [preço personalizado](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) de um item do carrinho sem excluir e adicionar novamente o item. Defina o atributo de extensão `reset_custom_price` como `true` em uma solicitação `PUT /V1/carts/:cartId/items/:itemId`. <!-- ACCS-2189 -->

```json
{
  "cartItem": {
    "item_id": 8,
    "quote_id": "17",
    "sku": "hat",
    "qty": 1,
    "extension_attributes": { "reset_custom_price": true }
  }
}
```

### Excluir itens do carrinho dos descontos

Agora é possível excluir itens individuais do carrinho de descontos da regra de preço do carrinho, definindo o atributo de extensão `apply_discounts` como `false` em solicitações `POST /V1/carts/:quoteId/items` e `PUT /V1/carts/:cartId/items/:itemId`. <!-- ACCS-2190 -->

### Recuperar listas de desejos do cliente

Os novos pontos de extremidade REST a seguir permitem recuperar [listas de desejos do cliente](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-wishlists): <!-- ACCS-2330 -->

* `GET /V1/customers/:customerId/wishlists` retorna as listas de desejos do cliente.
* `GET /V1/customers/:customerId/wishlists/:wishlistId/items` retorna os itens em uma lista de desejos com suas opções de produtos salvas.

### Taxas personalizadas de imposto

As taxas personalizadas retornadas pelo webhook `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.custom_fees` agora são enviadas para o webhook `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` como itens com o código `oope_custom_fee_<fee code>`, para fins de tributação. <!-- ACCS-2274 -->

### Pesquisar eventos e webhooks no Administrador

As páginas **[!UICONTROL Events List]** ([!UICONTROL System] > [!UICONTROL Events] > [!UICONTROL Events List]) e **[!UICONTROL Webhooks List]** ([!UICONTROL System] > [!UICONTROL Webhooks] > [!UICONTROL Webhooks List]) no [!DNL Commerce Admin] têm um layout pesquisável reprojetado. Pesquise por módulo, evento ou nome do webhook, selecione um item para exibir seu esquema de carga (nomes e tipos de campo) em um painel ao lado da lista e copie o esquema como JSON. <!-- CEXT-6999 -->

### Aplicar configurações do catálogo de endereços da empresa durante o registro da loja

A mutação [`createCompany` do GraphQL &#x200B;](https://developer.adobe.com/commerce/webapi/graphql/schema/b2b/company/mutations/create#create-a-company-with-address-book-settings) agora aceita uma entrada `config` opcional que aplica as configurações do catálogo de endereços da empresa (`address_book_enabled` e `custom_shipping_address_enabled`) quando a empresa é criada. <!-- USF-4527 -->

Essa opção está desabilitada por padrão. Para habilitá-lo, navegue até [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Company Configuration] > [!UICONTROL General] e defina **[!UICONTROL Allow Company Configuration on Storefront Registration]** como **Sim**. Este campo aparece somente quando **[!UICONTROL Allow Company Registration from the Storefront]** está definido como **Sim**.

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Uma configuração opcional está disponível para reduzir chamadas repetidas para o webhook `collect_taxes`. Entre em contato com o Gerente de sucesso do cliente da Adobe Commerce para ativá-lo.

* A carga do webhook `collect_taxes` agora inclui `is_virtual` para cada item e `parent_code` para itens filho de pacotes de preço dinâmico. <!-- CEXT-7035, CEXT-7049 -->

* Correção de um problema em que a mutação do GraphQL `addProductsToCart` podia retornar o preço original para novos itens em vez dos preços de item retornados pelo webhook. <!-- CEXT-7019 -->

* Correção de um problema em que o webhook `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` não removia as taxas fornecidas por transportadoras fora do processo. <!-- ACCS-2251 -->

* Correção de um problema em que as alterações feitas no webhook `observer.rma_save_before` não eram salvas por meio de REST ao usar atributos personalizados. <!-- CCSAAS-5728 -->

* Correção de um problema em que o Administrador retornava um erro 404 após criar uma cotação negociável. <!-- CCSAAS-5864 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Novembro de 2026 - versão #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 18 de novembro de 2026.

>[!BEGINSHADEBOX]

### Resenhas do produto

[Resenhas de produtos](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/marketing/merchandising/product-reviews/product-reviews) já estão disponíveis para [!DNL Adobe Commerce as a Cloud Service]. <!-- ACCS-2277, ACCS-432 -->

As análises de produto estão desativadas por padrão. Para habilitar revisões, navegue até [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL Catalog] > [!UICONTROL Catalog] > [!UICONTROL Product Reviews], desmarque a caixa de seleção [!UICONTROL Use System Value] e defina [!UICONTROL Enabled] como **Sim**.

Use a consulta do GraphQL [`reviews`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/reviews) para recuperar revisões e a mutação [`createProductReview`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/mutations/create-review) para criar revisões.

### Atributos personalizados

Esta versão apresenta vários novos recursos REST e GraphQL para lidar com atributos personalizados:

* **Avisos de crédito**
  * O ponto de extremidade REST `GET /V1/creditmemos` agora pode filtrar avisos de crédito por valores de atributos personalizados. Use o nome de campo `custom_attributes.<code>` nos critérios de pesquisa, como `searchCriteria[filter_groups][0][filters][0][field]=custom_attributes.is_appeasement`. <!-- ACCS-2158, ACCS-1915, ACCS-2159, ACCS-2221 -->

  >[!IMPORTANT]
  >
  >Esse recurso está desativado por padrão. Para ativá-lo, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

* **Pedidos**
  * O novo ponto de extremidade REST `POST /V1/orders/:orderId/customAttributes` adiciona ou atualiza atributos personalizados em uma ordem existente. <!-- ACCS-2137 -->
* **Devoluções**
  * As Autorizações de devolução de mercadoria (RMAs) agora aceitam atributos personalizados na própria devolução, além de itens de devolução. <!-- CEXT-6925 -->
    * Os pontos de extremidade REST `/V1/returns` salvam e retornam `custom_attributes` no retorno.
    * O tipo `Return` do GraphQL inclui um campo `custom_attributes`.
  * Quando um retorno tem um atributo personalizado `return_address`, o Commerce usa esse endereço em vez do endereço de retorno configurado. Você pode definir este atributo através dos pontos de extremidade REST `/V1/returns` ou do webhook `observer.rma_save_before`. <!-- ACCS-2184 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um problema em que salvar as configurações de integração do [!DNL AEM Assets] por meio do ponto de extremidade REST do `PUT /V1/system/config` não sincronizava as imagens do produto. <!-- ACCS-2282 -->

* Correção de um problema em que o seletor de SKU de presente em uma regra de preço de carrinho de presente gratuito não era aberto quando várias fontes de inventário eram ativadas. <!-- ACCS-2208 -->

* Correção de um problema em que os compradores B2B não podiam retornar os itens entregues na loja quando os produtos eram removidos do catálogo compartilhado de sua empresa. <!-- ACCS-2283, AC-19727 -->

* Correção de um problema em que os clientes recebiam um email adicional &quot;Você foi vinculado a uma empresa&quot;. <!-- ACCS-2292, ACCS-856 -->

* Cotações e modelos de cota negociáveis agora incluem um campo do GraphQL `created_by` que inclui o nome do vendedor e o nome do comprador. <!-- USF-4511 -->

* Correção de um problema em que o ponto de extremidade REST `POST /V1/customers` retornava um erro 400. <!-- CCSAAS-5786 -->

* Salvar um cliente não salva mais os endereços inalterados. <!-- CCSAAS-5599 -->

* Correção de um problema em que pedidos simultâneos para o mesmo produto com [!UICONTROL Manage Stock] desativado podiam falhar. <!-- CCSAAS-5778, ACP2E-5457 -->

* Correção de um problema em que o ponto de extremidade REST `POST /V1/invoice/:invoiceId/refund` retornava um erro quando você reembolsava a quantidade faturada total restante. <!-- CCSAAS-5794, AC-16056 -->

* Melhora no desempenho do ponto de extremidade REST `GET /V1/products`. <!-- CCSAAS-4664 -->

* As importações de CSV de produtos agora oferecem suporte a URLs de imagem que não terminam com uma extensão de nome de arquivo. <!-- CCSAAS-5605 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Novembro de 2026 - versão #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 10 de novembro de 2026.

>[!BEGINSHADEBOX]

### Aplicar atributos personalizados ao adicionar produtos ao carrinho

Agora é possível aplicar atributos personalizados a itens do carrinho com a [`addProductsToCart` mutação](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/add-products) especificando uma matriz de pares de chave/valor no campo `CartItemInput.custom_attributes`. <!-- ACCS-1980 -->

### Alterar atributos de item de devolução

O novo `observer.rma_save_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) permite ler um retorno e seus itens antes de o retorno ser salvo e modificar valores de atributo. <!-- ACCS-2062 -->

* A carga inclui itens de retorno quando o salvamento cria ou edita itens, como quando um retorno é criado no [!DNL Commerce Admin], por meio de REST ou da mutação do GraphQL `requestReturn`.
* O webhook é executado como parte do salvamento do retorno. Se um webhook obrigatório falhar, o retorno não será salvo.

### Excluir itens das remessas

O novo `plugin.magento.out_of_process_shipping_methods.api.shipment_item_filter.filter` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) permite excluir itens de pedido de novas remessas, como itens que um terceiro preenche. <!-- ACCS-2088 -->

### Incluir endereços de entrega

Novas ordens não virtuais criadas por meio dos pontos de extremidade REST `POST /V1/orders` e `PUT /V1/orders/create` agora exigem um [endereço de entrega](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#shipping-address-requirement-for-new-orders). As solicitações sem um endereço de entrega retornam um erro HTTP 400. Essa alteração evita que pedidos sem informações de envio causem falhas de e-mail de pedidos. <!-- CCSAAS-5351 -->

Para criar um pedido sem um endereço de entrega:

* Defina `is_virtual` como `1` quando o pedido contiver somente produtos digitais.
* Coloque o pedido de um carrinho usando o terminal `PUT /V1/carts/:cartId/order`.

### Recuperar [!DNL AEM Assets] imagens de categoria

Os tipos de GraphQL `CategoryInterface` e `CategoryTree` agora incluem um campo [`asset_role_image`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/interfaces/category#aem-assets-category-images) que retorna a imagem de categoria atribuída de [!DNL AEM Assets]. <!-- ACCS-2180 -->

### Recuperar saldos de crédito de armazenamento do cliente

O novo ponto de extremidade REST [`GET /V1/customers/:customerId/balance`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit#retrieve-a-customers-store-credit-balance) retorna o saldo de crédito de loja de um cliente. Este ponto de extremidade requer a permissão [!UICONTROL Manage Store Credit Balances]. <!-- CCSAAS-5274 -->

### Recuperar totais de linhas de itens de fatura

O tipo de GraphQL [`InvoiceItemInterface`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/interfaces/invoice-item#invoice-item-row-totals) agora inclui um campo `row_total` que retorna o subtotal de linha armazenado para um item de fatura. <!-- USF-4460 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um problema em que [!DNL AEM Assets] imagens do produto eram retornadas sem funções de imagem nas consultas de produto do GraphQL. Para restaurar funções de imagem para produtos que foram exportados antes desta correção, [ressincronize o feed de dados do produto](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports). <!-- ACCS-2180 -->

* Correção de um problema em que opções de produto configuráveis, como cor ou tamanho, estavam ausentes em `selected_options` nas respostas de pedido do GraphQL quando o item de pedido também tinha opções personalizadas. <!-- CCSAAS-5722 -->

* Correção de um problema em que as regras do Catálogo de endereços da empresa eram aplicadas aos usuários da empresa em sites em que as empresas eram desativadas. <!-- ACCS-2138 -->

* Correção de um problema em que o ponto de extremidade REST `POST /V1/orders/:orderId/edit/start` retornava um erro 404 ao editar um pedido com um endereço de entrega modificado. <!-- ACCS-2220 -->

* Correção de um problema em que a mutação do GraphQL `requestReturn` falhava quando um atributo personalizado de item de retorno opcional era enviado com um valor vazio. <!-- CCSAAS-5628 -->

* Correção de um problema em que o processamento de estoque poderia parar quando os produtos eram excluídos após uma ação em massa [!UICONTROL Update attributes]. <!-- CCSAAS-5713 -->

* Correção de um problema em que os emails de lembrete de carrinho abandonado podiam enviar emails de lembrete adicionais. <!-- CCSAAS-5707 -->

* Correção de um problema em que os emails de alerta de preço e de back-in-stock não eram enviados. <!-- ACCS-2268 -->

* Correção de um problema em que o webhook `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` podia omitir `custom_attributes`. <!-- CEXT-6870, CEXT-6959 -->

* Correção de um problema em que a mutação do GraphQL `addProductsToCart` podia retornar um erro ao usar o coletor de totais fora de processo. <!-- ACCS-2263, CEXT-6986 -->

* Correção de um problema em que as consultas e as mutações do carrinho do GraphQL podiam retornar um erro após a exclusão de um produto configurável do carrinho.<!-- CCSAAS-5721 -->

* Correção de um problema em que salvar ou recuperar um cliente com muitos endereços salvos poderia atingir o tempo limite. <!-- CCSAAS-5599 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Outubro de 2026 - versão #3

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 28 de outubro de 2026.

>[!BEGINSHADEBOX]

### Adicionar variáveis personalizadas para ordenar emails de comentário

O `observer.email_order_comment_set_template_vars_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) já está disponível. Use-o para adicionar ou alterar variáveis de modelo no email de comentário da ordem antes que o email seja renderizado. <!-- ACCS-2087 -->

### Restituição de crédito de armazenamento

O ponto de extremidade REST [`POST /V1/creditmemo/refund` &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit) agora aceita um campo `extension_attributes.refund_to_store_credit_amount` opcional que reembolsa todo ou parte de um memorando de crédito para o crédito de loja do cliente.<!-- ACCS-2068 -->

Duas [novas permissões de função de Administrador](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/customers/customer-accounts/store-credit/store-credit-using#store-credit-role-resources) controlam o acesso para armazenar crédito: <!-- ACCS-1961 -->

* [!UICONTROL Customers] > [!UICONTROL All Customers] > [!UICONTROL Manage Store Credit Balances]
* [!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Orders] > [!UICONTROL Actions] > [!UICONTROL Create] > [!UICONTROL Can Spend Store Credit]

### Enviar emails transacionais

Agora você pode assinar os seguintes eventos no [!DNL Adobe I/O Events] e usar o [!DNL App Builder] para enviar emails transacionais de uma plataforma de email de terceiros: <!-- ACCS-1929 -->

* `observer.company_customer_assign_email_send_after` - Um cliente recebe o email de atribuição da empresa. A carga inclui detalhes da empresa e do cliente.
* `plugin.inventory_in_store_pickup_sales_api.api.notify_orders_are_ready_for_pickup.execute` - Os pedidos estão marcados como prontos para retirada na loja.
* `plugin.purchase_order.api.purchase_order_management.reject_purchase_order` - Uma ordem de compra foi rejeitada.

<!-- Not including AGENTCOM-2023 (epic incomplete)  -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um problema em que novos pedidos, faturas e remessas demoravam mais para serem exibidos nas grades de vendas de [!DNL Commerce Admin]. <!-- ACCS-2122 -->

* Correção de um problema em que salvar um produto poderia definir a quantidade vendável de seus produtos relacionados como 0. <!-- ACCS-2139 -->

* Correção de um problema em que produtos sem uma atribuição de categoria podiam ser adicionados ao carrinho por meio do GraphQL sem as permissões de categoria apropriadas. <!-- CCSAAS-5560 -->

* Correção de um problema em que mover uma categoria poderia criar uma categoria duplicada. <!-- MDEE-1473 -->

* Correção de um problema em que os pontos de extremidade REST `/V1/products/external-media` falhavam. <!-- ACCS-1776 -->

* Correção de um problema em que o ponto de extremidade REST `PUT /V1/companyCredits/:id` retornava um erro 400 quando o campo `credit_comment` não estava vazio. O comentário foi salvo. <!-- ACCS-2141 -->

* Desaprovações, avisos e avisos do PHP não fazem com que as solicitações falhem. Essas mensagens são registradas e a solicitação é concluída. <!-- CCSAAS-5602 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Outubro de 2026 - versão #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 20 de outubro de 2026.

>[!BEGINSHADEBOX]

<!-- CCSAAS-5510, ACCS-1756, ACCS-432, MDEE-1415, PAY-6085 not included due to pending epics and other dependencies -->

### Gerenciar regiões de país personalizadas

Os novos [endpoints da REST API](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-regions) permitem que as integrações gerenciem regiões personalizadas, como estados ou províncias, para países que não são cobertos pelos dados de região padrão.

As regiões padrão (sistema) não podem ser alteradas ou removidas. Esses pontos de extremidade exigem a permissão [!UICONTROL Manage Country Regions]. <!-- ACCS-1937 -->

* `GET /V1/directory/countries/:countryId/regions` - Listar e pesquisar as regiões de um país.
* `POST /V1/directory/countries/:countryId/regions` - Criar até 500 regiões personalizadas em uma única solicitação. Se alguma região falhar na validação, nenhuma região será criada.
* `PUT /V1/directory/countries/:countryId/regions/:regionId` - Atualizar uma região personalizada.
* `DELETE /V1/directory/countries/:countryId/regions/:regionId` - Excluir uma região personalizada.

### Assinar eventos de endereço do cliente

As integrações agora podem assinar os seguintes eventos por meio do [!DNL Adobe I/O Events] para sincronizar alterações aos catálogos de endereços de clientes registrados. Os endereços de check-out de convidado não acionam esses eventos. <!-- ACCS-2095 -->

* `observer.customer_address_delete_commit_after` - Um endereço de cliente foi excluído.
* `observer.customer_address_save_commit_after` - Um endereço de cliente foi criado ou atualizado.

### Validar arquivos carregados e importados

Agora você pode fornecer uma soma de verificação SHA-256 opcional ao solicitar um URL de upload pré-assinado. Envie o mesmo valor no cabeçalho `x-amz-checksum-sha256` ao carregar o arquivo. <!-- ACCS-1464 -->

* GraphQL - Especifique o campo `checksum_sha256` como entrada para a [`initiateUpload` mutação](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#checksum-validation).
* REST - Use o novo ponto de extremidade [`POST /V1/media/initiate-upload-with-checksum`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads#initiate-the-upload-with-a-checksum) com o campo `checksumSha256`.

### Exibir totais de ordem em uma cadeia de edição de ordem

O tipo de GraphQL `Customer` agora inclui um campo `chain_totals(filter: CustomerChainTotalsFilterInput)` que retorna totais agregados em cada ordem em uma cadeia de edição de ordem. Filtrar por qualquer número de ordem na cadeia com `original_number`. Somente a condição `eq` tem suporte. Este campo usa o mesmo sinalizador de recurso que o filtro de pedido `original_number`, que está desabilitado por padrão. <!-- ACCS-1443 -->

O [!DNL Commerce Admin] também pode exibir totais consolidados em uma cadeia de edição de pedidos na grade [!UICONTROL Order Chains] ([!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Order Chains]) e em um resumo [!UICONTROL Order Chain Totals] na exibição detalhada da cadeia de pedidos.

Para ativar esses campos, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

### Verificar disponibilidade no nível do estoque

A nova consulta do GraphQL [`stockAvailability(skus: [String!]!)`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/stock-availability) retorna disponibilidade no nível do estoque para até 100 SKUs. <!-- ACCS-2079 -->

>[!IMPORTANT]
>
>Esta versão inclui alterações na consulta do GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/source-availability).
>
>* Os campos `is_saleable` e `backorder_message` foram removidos de `sourceAvailability`. Em vez disso, solicite-os da consulta `stockAvailability`.

### Estoque e quantidade de feed de produto

Os feeds de produto agora exportam as configurações de estoque e quantidade do carrinho por meio do atributo de produto personalizado `ac_inventory`, e a classe de imposto e o atributo definidos pelos atributos de produto personalizados `ac_tax_class` e `ac_attribute_set`. <!-- ACCS-1981, MDEE-1129 -->

<!-- needs link pending COMDOX-1862 -->

Como esses pontos de extremidade externos foram alterados, é necessário [ressincronizar o feed de dados manualmente](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports).


### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um problema em que as imagens de categoria não eram retornadas no GraphQL quando [!DNL AEM Assets] era o proprietário da visualização. <!-- ACCS-1943 -->

* Correção de um problema em que a criação de uma categoria retornava um erro ao usar [!DNL AEM Assets]. <!-- CCSAAS-5562 -->

* Correção de um problema em que os emails de compartilhamento do registro de presentes não eram enviados. <!-- CCSAAS-5312 -->

* Correção de um problema em que a mutação do GraphQL `placeOrder` podia retornar um erro ao solicitar títulos de imposto de remessa. <!-- CCSAAS-5569 -->

* Correção de um problema em que a sincronização do feed de produto podia parar quando as opções de atributo tinham rótulos para lojas excluídas ou sem rótulos. <!-- ACCS-2097 -->

* Correção de um problema em que fazer um pedido de um carrinho criado por meio do `PUT /V1/carts/:cartId/order` poderia falhar após a autorização de pagamento. <!-- ACCS-2091, PAY-6857 -->

* Correção de um problema em que a criação de um pedido a partir do carrinho de compras de um cliente no [!DNL Commerce Admin] poderia alterar o total de autorização de pagamento e remover os endereços do carrinho de vitrine do cliente. <!-- ACCS-2100 -->

* Aplicar ou remover um desconto de envio por meio da API REST enquanto um pedido está sendo feito no mesmo carrinho agora retorna um erro com nova tentativa. <!-- ACCS-2077 -->

* Os eventos de salvamento de produtos (`observer.catalog_product_save_commit_after` e `observer.catalog_product_save_after`) agora incluem produtos relacionados, de venda adicional e de venda cruzada atuais quando os links de produtos são adicionados, atualizados ou removidos. <!-- ACCS-2049 -->

* Os pontos de extremidade REST `/V1/returns` agora salvam e retornam atributos personalizados. <!-- CCSAAS-5588 -->

* Correção de um problema em que o campo `telephone` era obrigatório na entrada do GraphQL `CartAddressInput`, o que poderia impedir que os métodos de envio fossem exibidos no check-out. <!-- ACCS-1944 -->

* Correção de um problema em que preços especiais com um intervalo de datas eram exportados usando o fuso horário padrão em vez do fuso horário do site. <!-- ACCS-2101 -->

* Correção de um problema em que os custos e impostos de envio não interagiam corretamente para pedidos feitos pelo GraphQL. <!-- ACCS-1995 -->

* Correção de um problema em que a ativação de [!UICONTROL Company] e [!UICONTROL Shared Catalog] no escopo do site falhava. <!-- ACCS-1999 -->

* Correção de um problema em que alguns produtos configuráveis paravam de ser sincronizados com o catálogo quando um produto secundário tinha um valor vazio para um atributo configurável. <!-- ACCS-2107 -->

* Correção de um problema em que [!UICONTROL New Return] emails podiam ser enviados sem os itens retornados listados quando a condição, a resolução ou o motivo de um item não era definido. <!-- CCSAAS-5585 -->

* Correção de um problema em que a página [!UICONTROL Catalog] > [!UICONTROL Categories] em [!DNL Commerce Admin] não carregava lojas com atributos de categoria sem tipo de entrada. <!-- CCSAAS-5582 -->

* Correção de um problema em que o escopo [!UICONTROL Global] não podia ser aberto em [!UICONTROL Content] > [!UICONTROL Design] > [!UICONTROL Configuration]. <!-- CCSAAS-5583 -->

* Correção de um problema em que os usuários administradores sem permissão para editar o preço ou status do produto não podiam abrir a página [!UICONTROL Add Product]. <!-- CCSAAS-5584 -->

* Correção de um problema em que o formulário de alíquota do imposto não era aberto no modo de várias lojas. <!-- ACCS-2102 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Outubro de 2026 - versão #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de produção em 7 de outubro de 2026.

>[!BEGINSHADEBOX]

### Acessar detalhes da empresa no webhook de taxas de envio

A carga de webhook `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` agora inclui o `company_id` do carrinho e atributos personalizados da empresa, portanto, as integrações de envio de [!DNL App Builder] podem determinar a qualificação, como frete grátis, sem ligar para [!DNL Commerce]. Mapeie os campos `rateRequest.company` na configuração [!UICONTROL Hook Fields] do webhook. <!-- CCSAAS-5485 -->

### Gerenciar regras de preço de catálogo em REST

Os novos [pontos de extremidade de API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/catalog-price-rules) permitem que as integrações gerenciem e pesquisem [regras de preço de catálogo](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) de forma programática. <!-- ACCS-1621 -->

Os pontos de extremidade a seguir estão protegidos pela permissão `Magento_CatalogRule::promo_catalog`, que também protege a tela Regra de Preço do Catálogo de Administração. É necessário acesso de administrador ou nível de integração para usar este endpoint.

* `GET /V1/catalogPriceRules/metadata` - Descubra as ações de desconto permitidas e os atributos de condição, com seus operadores e fontes de valor.
* `GET /V1/catalogPriceRules/search` - Lista e regras de pesquisa com o searchCriteria padrão (filtros, classificação, paginação).
* `GET /V1/catalogPriceRules/:ruleId` - Obter uma regra, incluindo sua árvore de condição completa.
* `POST /V1/catalogPriceRules` - Criar uma regra.
* `PUT /V1/catalogPriceRules/:ruleId` - Atualizar uma regra. Envie somente os campos que deseja alterar.
* `DELETE /V1/catalogPriceRules/:ruleId` - Excluir uma regra.

### Proteger uploads pré-assinados com o reCAPTCHA

Agora você pode exigir a validação [!DNL Google reCAPTCHA] na [`initiateUpload` mutação do GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload) para proteger os carregamentos de arquivos pré-assinados. Para habilitar esta configuração no [!DNL Admin], navegue até [!UICONTROL **Habilitar para Carregamento Pré-assinado**] em [!UICONTROL **Lojas**] > [!UICONTROL **Configuração**] > [!UICONTROL **Segurança**] > [!UICONTROL **Loja Google reCAPTCHA**]. <!-- CCSAAS-5490 -->

### Criar atributos personalizados para retornos com REST

Os pontos de extremidade da API REST `/V1/returns` aceitam atributos personalizados em itens de retorno (RMA), de modo que integrações de back-end, como sistemas de gerenciamento de pedidos, podem sincronizar campos de retorno sem usar a API GraphQL da loja.

Defina valores de atributos de arquivo e imagem com uma chave do fluxo `/V1/media/initiate-upload` e `finish-upload`. <!-- CCSAAS-5502 -->

### Restringir o registro da empresa guest

Uma nova opção de configuração permite impedir que clientes convidados não autenticados registrem uma empresa da loja por meio da mutação do GraphQL `createCompany`.

Esta opção não está disponível no [!DNL Commerce Admin]. Para habilitá-lo, defina o sinalizador de configuração `btob/company/restrict_guest_company_registration` como `1` com o ponto de extremidade de API REST [`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config):

```json
{
  "config": {
    "btob/company/restrict_guest_company_registration": "1"
  }
}
```

Quando habilitado, [!DNL Commerce] bloqueia chamadores convidados da mutação `createCompany` e da consulta `isCompanyEmailAvailable`. <!-- ACCS-1823 -->

### Auditar um pedido por meio do GraphQL

O objeto de entrada do GraphQL `CustomerOrdersFilterInput` agora oferece suporte a um campo `original_number` que permite filtrar em qualquer número de pedido em uma cadeia de edição de pedido. A resposta retorna a ordem original e todas as ordens criadas a partir de edições subsequentes como uma única cadeia, correspondendo ao filtro `order_original_id` em REST. <!-- ACCS-1442 -->

Para ativar esse recurso, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

### Agendar regras de preço de catálogo por data e hora

Agora você pode definir a hora do dia para uma [regra de preço de catálogo](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) iniciar ou terminar em [!DNL Commerce Admin]. <!-- ACCS-1762 -->

### Aplicar descontos de envio personalizados por meio da API REST do administrador

Agora você pode aplicar um [desconto de envio](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/shipping-discounts) arbitrário a um carrinho por meio da API REST de administração, para casos que não se encaixam em uma regra de preço de carrinho.

Use `POST /V1/carts/:cartId/shipping-discount` para definir o desconto. É necessário acesso de administrador ou nível de integração para usar este endpoint. <!-- ACCS-1156 -->

### Adicionar itens ao carrinho a um preço personalizado

Agora é possível definir um [preço personalizado em um item de carrinho](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) adicionando o atributo de extensão `custom_price` aos pontos de extremidade REST padrão adicionar ou atualizar item de carrinho (`POST /V1/carts/:cartId/items` e `PUT /V1/carts/:cartId/items/:itemId`). Você deve fornecer um token de administrador ou integração para definir um preço personalizado. As solicitações com um preço negativo ou um tipo de produto não compatível, como um produto combinado com preços dinâmicos, são rejeitadas. <!-- ACCS-1155 -->

```json
{
  "cartItem": {
    "sku": "t-shirt",
    "qty": 1,
    "quote_id": 17,
    "extension_attributes": { "custom_price": 15.00 }
  }
}
```

Os pontos de extremidade `GET /V1/carts/:cartId` e `GET /V1/carts/:cartId/items` também retornam o valor `custom_price`.

### Isolar carrinhos criados pelo administrador dos carrinhos de vitrine

Um recurso de aceitação, desativado por padrão, isola os carrinhos que os administradores e as integrações podem criar por meio da API REST do carrinho de vitrine ativo do cliente. Quando habilitado, o `POST /V1/customers/:customerId/carts` sempre cria um novo carrinho inativo que os chamadores de administração e integração podem gerenciar pelos pontos de extremidade REST do carrinho sem alterar o carrinho da loja do comprador. <!-- ACCS-1153 -->

Para ativá-lo, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

### Enviar emails transacionais por meio de plataformas de terceiros

Os novos eventos permitem enviar emails transacionais de uma plataforma de email de terceiros, como [!DNL Salesforce Marketing Cloud], até [!DNL App Builder]. Inscrever-se nos seguintes eventos por meio de [!DNL Adobe I/O Events]: <!-- ACCS-1929 -->

* `observer.customer_balance_save_after` - Um saldo de crédito de armazenamento foi salvo. Adicione uma regra de assinatura em que `notify_by_email` seja igual a `1` para receber um email de notificação de crédito por loja.
* `observer.giftcard_item_email_send_after` - Um email de cartão-presente é enviado para um item do pedido. A carga inclui todos os códigos de cartão-presente do item.
* `plugin.customer.api.account_management.activate` - Um cliente confirma sua conta.
* `plugin.negotiable_quote.api.negotiable_quote_management.decline` - Cotação negociável recusada.

### Limites de API em massa

A [API em massa](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints) agora impõe um número máximo de entidades por solicitação. As solicitações que excedem o limite retornam um erro. O campo [!UICONTROL Maximum Entities Per Bulk Request] não configurável na [Referência de Configuração](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/config/general/bulk-api) mostra o limite. Para obter mais informações, consulte [Segurança de API](https://developer.adobe.com/commerce/webapi/get-started/api-security#input-limit-for-rest-endpoints). <!-- ACCS-703 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* O [!DNL Commerce Admin] agora exibe um aviso ao criar ou editar um webhook que inclui o cabeçalho `X-OW-EXTRA-LOGGING` do Adobe I/O Runtime definido como `on`. O cabeçalho é destinado à depuração e não é recomendado na produção. <!-- CCSAAS-5486 -->

* Os arquivos carregados por meio de URLs de upload S3 pré-assinados agora têm verificações adicionais de malware. <!-- ACCS-1463 -->

* Correção de um problema em que a quantidade comercializável podia ser reportada incorretamente para produtos, o que poderia bloquear as verificações de adição ao carrinho, REST e estoque da GraphQL. <!-- ACCS-1908 -->

* Correção de um problema em que a grade do cliente [!DNL Commerce Admin] exibia linhas duplicadas para clientes B2B que pertenciam a uma empresa. <!-- ACCS-1143 -->

* Correção de um problema em que salvar a configuração de integração [!DNL AEM Assets] não registrava o locatário. <!-- ACAP-1317 -->

* Correção de um problema em que um preço especial podia durar a data de expiração. <!-- CCSAAS-5499 -->

* Correção de um problema em que a grade [!UICONTROL Return Items] não era carregada para um retorno pendente. <!-- CCSAAS-5514 -->

* Correção de um problema em que a solicitação de preços ou totais do carrinho podia retornar um erro quando o carrinho continha um item indisponível. <!-- CEXT-6776 -->

* Solução de um problema em que o consumidor de inventário poderia sobrecarregar a fila de mensagens ao tentar encontrar uma SKU ausente. <!-- ACCS-1976 -->

* A consulta do GraphQL `customerDownloadableProducts` agora retorna metadados de arquivo para produtos baixáveis configurados com uma URL externa, para que as vitrines possam determinar o tipo de arquivo e se o ativo deve ser aberto ou baixado. <!-- ACCS-1735 -->

* A consulta do GraphQL `sourceAvailability` agora aplica permissões de catálogo e categoria compartilhadas B2B, de modo que os compradores recebem estoque por origem somente para produtos que têm permissão para ver. <!-- ACCS-1888 -->

* Correção de um problema em que os clientes não podiam definir uma senha no link do email de boas-vindas e os clientes recém-criados não apareciam na grade do cliente [!DNL Commerce Admin]. <!-- ACCS-1979 -->

* Correção de um problema em que os pedidos editados por meio da API REST de edição de pedido podiam salvar itens com o preço errado. <!-- ACCS-1982 -->

* Correção de um problema em que os produtos removidos do catálogo compartilhado de uma empresa permaneciam visíveis na loja e eram silenciosamente descartados do carrinho. <!-- CCSAAS-5544 -->

* Correção de um problema em que um produto de catálogo compartilhado em uma categoria negada ao grupo de clientes aparecia na loja, mas não podia ser adicionado ao carrinho. Uma permissão de negação de categoria agora tem prioridade sobre a associação ao catálogo compartilhado. <!-- CCSAAS-5549 -->

* Correção de um problema em que fazer um pedido por meio do GraphQL poderia retornar um erro quando um item de imposto de remessa não tinha um título. <!-- CCSAAS-5552 -->

* Correção de um problema em que o ponto de extremidade REST `GET /V1/customers/:customerId/companyRoles` retornava permissões vazias para um administrador de empresa. <!-- ACCS-1998 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Setembro de 2026 - versão #2

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram adicionados aos ambientes de Produção em 22 de setembro de 2026.

>[!BEGINSHADEBOX]

### Anexar arquivos e imagens para retornar solicitações

Os clientes agora podem carregar arquivos e imagens ao enviar uma solicitação de retorno por meio da mutação do GraphQL [`requestReturn`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/mutations/request-return/#request-a-return-with-an-image-attachment) da vitrine. Use a [`initiateUpload` mutação](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#recaptcha-validation) para carregar o arquivo e atribuir a chave retornada a um atributo personalizado de item de retorno. <!-- CCSAAS-5410 -->

### Controlar aparência da origem do inventário

Cada origem de inventário agora inclui um botão de alternância [!UICONTROL **Visível na Loja**] na [página de edição de origem](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/inventory/sources/sources-add) em [!DNL Commerce Admin] ([!UICONTROL **Lojas**] > [!UICONTROL **Inventário**] > [!UICONTROL **Fontes**]). A consulta do GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) retorna informações de estoque somente para fontes que você sinaliza como visíveis. As fontes estão ocultas por padrão. <!-- ACCS-1645 -->

### Guia de remessas de várias origens

Quando um pedido contém itens indicados a diferentes fontes de inventário, a página [!DNL Commerce Admin] [!UICONTROL **Seleção de Source**] agora orienta automaticamente você pela seleção da origem apropriada para cada item. <!-- ACCS-1832 -->

### Detalhes de disponibilidade da fonte de consulta para a loja

A consulta do GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) agora retorna informações adicionais para vitrines:

* Cada origem inclui seu sinalizador `name` e `is_pickup_location_active`, portanto, as vitrines podem exibir nomes de origem e identificar locais de coleta ativos na loja. <!-- ACCS-1614 -->

* O tipo `SourceAvailability` agora inclui os campos `is_saleable` e `backorder_message`, portanto as vitrines podem [!UICONTROL Add to Cart] na verdadeira viabilidade de venda em vez de estoque físico. <!-- ACCS-1858 -->

### Recuperar permissões do cliente

Um novo ponto de extremidade REST [!DNL Commerce] (`GET /V1/customers/:customerId/companyRoles`) retorna todas as funções e permissões de empresa atribuídas a um cliente. O tipo `CompanyBasicInfo` do GraphQL agora também inclui dados de `role_id`, `role_name` e permissão, para que as integrações possam recuperar as atribuições de função na empresa de um usuário em todas as contas associadas em uma única solicitação. <!-- ACCS-1617 -->

### Assinar um webhook para salvar fatura

O webhook `observer.sales_order_invoice_save_after` permite executar a lógica após salvar uma fatura. <!-- CEXT-6706 -->

### Exibir informações de origem nomeada

Quando um pedido contém itens com uma origem de estoque designada, o [!DNL Commerce Admin] agora rotula esses itens na página de exibição do pedido e na tela de seleção da origem da remessa, para que os comerciantes possam atender aos pedidos a partir da origem correta. <!-- ACCS-941 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Carrinho otimizado e carregamento de preço no nível de checkout para evitar problemas com um grande número de catálogos compartilhados. <!-- ACCS-1150 -->

* Correção de um problema em que as alterações de atributo de arquivo não eram respeitadas. <!-- CCSAAS-5395 -->

* Correção de um problema em que os dados de substituição de produto podiam estar inconsistentes. <!-- ACCS-1844 -->

* Correção de um problema em que as solicitações simultâneas da API REST podiam causar um erro 401 de forma intermitente. <!-- CCSAAS-5417 -->

* Correção de um problema em que a data de início ou de término de uma regra de preço do carrinho podia funcionar inesperadamente quando não havia uma hora explícita definida. <!-- ACCS-1856 -->

* Correção de um problema em que uma regra de preço do carrinho aceitava datas de início ou término inexistentes. <!-- ACCS-1902 -->

* Correção de um problema que impedia salvar a configuração do [!UICONTROL Catalog]. <!-- CCSAAS-5436 -->

* Correção de um problema que poderia ocorrer ao fazer solicitações simultâneas para a API de importação (`POST /V1/import/json`). <!-- ACCS-1053 -->

* Correção de um problema em que a quantidade vendável poderia relatar em excesso a disponibilidade de produtos com uma origem de inventário nomeada. <!-- ACCS-1103 -->

* Correção de um problema em que a API de Comentário do Pedido (`POST /V1/orders/{id}/comments`) não respeitava a diferenciação entre maiúsculas e minúsculas. <!-- ACCS-1752 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Setembro de 2026 - versão #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram publicados para produção em 8 de setembro de 2026.

>[!BEGINSHADEBOX]

### Adobe Commerce as a Cloud Service atualizado para 2.4.9

[!DNL Adobe Commerce as a Cloud Service] agora contém todas as alterações de [!DNL Adobe Commerce] versão 2.4.9.

Consulte as [notas de versão do Adobe Commerce 2.4.9](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/release/notes/adobe-commerce/2-4-9) para obter mais informações.

### Sincronizar configurações de sandbox e produção por meio da API REST

Os novos pontos de extremidade da API REST [`GET` e `PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) permitem que as integrações leiam e atualizem os valores de configuração do sistema Commerce, incluindo:

* Armazenar informações
* Configurações de remessa e imposto
* Configurações do método de pagamento
* Configurações B2B e da empresa

Esses pontos de extremidade permitem que os administradores sincronizem a configuração entre ambientes programaticamente, em vez de reconfigurar manualmente o [!DNL Commerce Admin]. A execução de `GET /V1/system/config` no ambiente de sandbox e a execução de `PUT /V1/system/config` com a configuração de sandbox recuperada anteriormente permite sincronizar as alterações de configuração de Sandbox para Produção. <!-- ACCS-607, CCSAAS-5346 -->

### Consultar a disponibilidade do inventário por meio do GraphQL

Uma nova consulta do GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) retorna a disponibilidade de estoque por origem para uma ou mais SKUs, para que as frentes de loja, como páginas de produto e categoria, possam exibir informações de estoque precisas para cada origem de estoque.

[Habilitar **Disponibilidade Por Source**](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/inventory/configuration/global-options). <!-- ACCS-933 -->

### Ler configurações persistentes de lista de desejos e compartilhamento de conta por meio do GraphQL

A consulta do GraphQL [`storeConfig`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/store-config/#query-a-stores-persistent-cart-and-account-sharing-configuration) agora retorna os valores de configuração `persistent_enabled`, `persistent_shopping_cart`, `persistent_options_wishlist` e `share_customer_accounts_scope`, para que as vitrines possam acessar as configurações do carrinho de compras persistente e da lista de desejos do comerciante sem entrar em contato com o suporte. <!-- USF-4051 -->

### Pesquisar pedidos do cliente por produto, SKU ou ID do pedido

A entrada do GraphQL [`CustomerOrdersFilterInput`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/customer) agora dá suporte a um campo `search` opcional que corresponde ao número do pedido, SKU do item ou nome do item, combinado com quaisquer outros filtros que você fornecer. <!-- USF-4290 -->

### Atualizar e excluir modelos de email personalizados por meio da API

Os novos pontos de extremidade de modelo de `PUT` e `DELETE` [email personalizado](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) permitem que as integrações atualizem e excluam modelos de email personalizados. <!-- CCSAAS-5091 -->

### Exibir grupos de opções e identificadores de produtos por meio da REST API

A chamada REST `GET /V1/products/:sku/options` agora retorna os campos `group` e `option_uids` para cada opção, correspondendo aos identificadores já disponíveis no GraphQL. <!-- ACCS-1370 -->

### Novos eventos de catálogo compartilhado

Os seguintes eventos de catálogo compartilhados estão disponíveis para assinatura usando [!DNL Adobe I/O Events]:<!-- ACCS-1532 -->

* Atribuição de categoria (`observer.shared_catalog_assign_categories`)
* Cancelamento de atribuição de categoria (`observer.shared_catalog_unassign_categories`)
* Atribuição de empresa (`plugin.magento.shared_catalog.api.company_management.assign_companies`)
* Cancelamento de atribuição da empresa (`plugin.magento.shared_catalog.api.company_management.unassign_companies`)
* Todos sem atribuição da empresa (`plugin.magento.shared_catalog.api.company_management.unassign_all_companies`)
* Salvar catálogo compartilhado (`plugin.magento.shared_catalog.api.shared_catalog_repository.save`)
* Exclusão de catálogo compartilhado (`plugin.magento.shared_catalog.api.shared_catalog_repository.delete`)

### Usar endereços da empresa em ordens de compra, cotações e devoluções

Os Catálogos de endereços da empresa agora se integram a workflows B2B adicionais. As empresas que usam um catálogo de endereços compartilhado veem endereços consistentes no escopo da empresa em:

* Ordens de compra
* Compra instantânea
* Registro de presentes
* Reordenar
* Devoluções e RMAs
* Faturas
* Entregas
* Avisos de crédito
* Cotações negociáveis
* Modelos de cotação

Para obter informações detalhadas, incluindo mutações do GraphQL e pontos de extremidade REST, consulte o [changelog de Pacote B2B de Compatibilidade de Loja](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/#storefront-compatibility-b2b-package-v1-0-24-2026-07-20).

<!-- USF-3629, USF-4187, USF-4188, USF-4189, USF-4191, USF-4192, USF-4193, USF-4194, USF-4195 -->

### Ocultar imagens de exibições de armazenamento em [!DNL AEM Assets]

A integração do [!DNL AEM Assets] agora dá suporte a um parâmetro `hiddenStoreViews`, portanto, as imagens importadas podem ter o escopo oculto em exibições de loja específicas. Isso permite que você mostre diferentes imagens de produto para diferentes lojas regionais ou demográficas. <!-- ACAP-1308 -->

### Integração de contas do PayPal no escopo do site

Os comerciantes agora podem realizar o autoatendimento de integração de uma conta do PayPal diferente no escopo do site diretamente do [!DNL Commerce Admin]. A Página Inicial dos Serviços de Pagamento agora inclui um botão **Conectar uma conta do PayPal diferente para um site**, que redireciona para a página Configuração de administração para métodos de pagamento. Consulte [Conectar uma conta diferente do PayPal para um site](https://experienceleague.adobe.com/pt-br/docs/commerce/payment-services/configure/connect-website-account) para obter mais informações. <!-- PAY-6961 -->

### Regras de preço do carrinho de presente gratuito

A [**regra de preço do carrinho de presente** gratuito](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-free-gift) agora está disponível na [!DNL Commerce Admin] para vitrines.
<!-- AC-17678 -->

Essa regra permite adicionar um produto de presente gratuito ao carrinho quando as condições da regra são atendidas. Quando uma regra exige uma escolha, os compradores podem selecionar uma SKU de presente usando a nova mutação do GraphQL [`selectFreeGiftForCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift), que oferece suporte a produtos de presente configuráveis e agrupáveis.

### Agendar regras de preço do carrinho por data e hora

Agora você pode definir a hora do dia em que deseja que uma [regra de preço do carrinho](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create#rule-information) comece ou termine em [!DNL Commerce Admin]. A grade Regras de preço do carrinho exibe os horários agendados e a API REST respeita um horário enviado em `from_date` e `to_date` em vez de definir a regra para meia-noite. <!-- ACCS-970 -->

<!-- commenting this out until the B2B compatibility package version is live. -->

<!-- ### Use a temporary shipping address at B2B checkout -->

<!-- B2B company customers can now enter a custom, temporary shipping address during checkout without saving it to the Company Address Book, when custom shipping addresses are allowed. For detailed information, see the [Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/) and view the **Storefront Compatibility B2B Package v1.0.28** section. USF-4310 -->

### Registrar edições de pedidos no histórico de pedidos

>[!IMPORTANT]
>
>Esse recurso está desativado por padrão. Para ativá-lo, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

Quando um pedido é editado, o Commerce agora pode adicionar um comentário legível ao histórico do novo pedido, que resume o que foi alterado em relação ao pedido substituído. <!-- ACCS-1157 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um problema que poderia ocorrer quando pedidos de convidados eram feitos usando o email de um cliente registrado. <!-- CCSAAS-5313 -->

* Correção de um problema em que execuções repetidas de exportação de dados podiam causar problemas de recursos. <!-- CCSAAS-5275 -->

* Correção de um problema de fallback com rótulos da galeria de mídia do GraphQL na integração [!DNL AEM Assets]. <!-- ACAP-1308 -->

* Correção de um problema com [!DNL PayPal] parâmetros SDK que poderia afetar a renderização do check-out. <!-- PAY-6961 -->

* Correção de um problema em que métodos de pagamento [!DNL Payment Services] sem suporte poderiam aparecer no check-out. <!-- PAY-6976 -->

* Correção de um problema em que as cargas de evento com campos com valor de matriz, como categoria de catálogo compartilhado e eventos de atribuição de empresa, podiam conter objetos vazios em vez dos dados esperados. <!-- CEXT-6554 -->

* Correção de um problema em que a configuração de vários atributos pesquisáveis de endereço do cliente ou do cliente podia causar erros de exibição. A grade do cliente agora o notifica quando o limite é atingido. <!-- CCSAAS-5303 -->

* Correção de um problema em que os URLs de imagem de categoria eram quebrados no feed de exportação de dados de categoria. <!-- ACCS-1571 -->

* Correção de um problema em que a atribuição ou o cancelamento simultâneo da atribuição de produtos em diferentes catálogos compartilhados podia falhar intermitentemente. <!-- CCSAAS-5287 -->

* A configuração **Usar nas Opções de Pesquisa** como Não, mantém o atributo visível como uma coluna de grade, mas não conta no limite de 16 colunas. <!-- CCSAAS-5370 -->

* Solução de um problema que poderia afetar a navegação do Administrador. <!-- CCSAAS-5232 -->

* Correção de um problema em que os carrinhos vazios podiam relatar totais diferentes de zero. <!-- ACCS-1730 -->

>[!ENDSHADEBOX]

## Agosto de 2026 - versão #1

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram publicados na Produção em 12 de agosto de 2026.

>[!BEGINSHADEBOX]

### Assinar um evento para pagamentos de fatura

Um novo evento `observer.sales_order_invoice_pay` é emitido quando um pagamento de fatura é registrado, para que as integrações possam assinar o evento, em vez de sondar as alterações de status da fatura. <!-- CEXT-5983 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um problema em que a busca das empresas atribuídas de um cliente por meio do GraphQL podia ser lenta. <!-- ACCS-1425 -->

>[!ENDSHADEBOX]

## Julho de 2026

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Os seguintes itens estarão disponíveis nos ambientes de produção a partir de 28 de julho de 2026.

>[!BEGINSHADEBOX]

### Editar pedidos com REST

>[!IMPORTANT]
>
>Esse recurso está desativado por padrão. Para ativá-lo, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

Novos pontos de extremidade de API [REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) replicam o recurso [!DNL Commerce Admin] [!UICONTROL **Editar Pedido**], permitindo integrações para editar um pedido de forma programática:

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | Copie o pedido em um novo carrinho editável e retorne a ID do carrinho. |
| `POST` | `/V1/orders/{orderId}/edit/submit` | Envie o carrinho modificado como um novo pedido e cancele o pedido original. |

Depois de chamar `edit/start`, modifique o carrinho retornado usando os pontos de extremidade REST padrão do carrinho e chame `edit/submit`. A nova ordem herda o método de pagamento da ordem original, a menos que você a substitua pelo carrinho e seja criada como uma substituição vinculada para o original cancelado. Ambos os pontos de extremidade exigem o recurso de ACL `Magento_Sales::actions_edit`. <!-- ACCS-1284 -->

### Filtrar pedidos e faturas por empresa

Os pontos de extremidade da API REST `GET /V1/orders` e `GET /V1/invoices` agora oferecem suporte à filtragem por `company_id` e `company_name`, permitindo que as integrações B2B recuperem pedidos ou faturas de uma empresa específica em uma única solicitação. <!-- ACCS-1111, CCSAAS-5076 -->

### Importar mais códigos de cupom por arquivo

O limite de importação de cupom em massa por arquivo pode ser ajustado entrando em contato com o Gerente de sucesso do cliente da Adobe Commerce ou criando um tíquete de suporte. <!-- CCSAAS-5176 -->

### Gerenciar modelos de email personalizados por meio da API

Os novos pontos de extremidade da REST API a seguir permitem que as integrações listem, recuperem e criem [modelos de email personalizados](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/):

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/V1/custom-email/templates` | Liste seus modelos de email personalizados, retornando a ID, o código, o assunto e o tipo de cada modelo. |
| `GET` | `/V1/custom-email/templates/{id}` | Recupere um único modelo, incluindo seu corpo e estilos. |
| `POST` | `/V1/custom-email/templates` | Crie um modelo de email personalizado e retorne sua ID atribuída pelo servidor. |

Use uma ID de modelo retornada com o ponto de extremidade `POST /V1/custom-email/send` em vez de pesquisar a ID manualmente.

Todos os pontos de extremidade `custom-email` exigem acesso ao `Marketing > Communications > Email template` [recurso de função](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/user-accounts/permissions-user-roles#step-2assign-resources). <!-- CCSAAS-5089, CCSAAS-5090 -->

### Gerenciar a sequência completa do pedido por meio da API REST

>[!IMPORTANT]
>
>Esse recurso é experimental e deve ser ativado entrando em contato com o Gerente de sucesso do cliente da Adobe Commerce ou criando um tíquete de suporte.

Novos pontos de extremidade de API REST [`orderChain`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) permitem que as integrações modifiquem uma ordem usando sua ID e resolvam automaticamente a cadeia completa de ordens editadas:

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | Criar uma fatura para a ordem, resolvendo os itens a serem faturados na cadeia de ordens. |
| `POST` | `/V1/orderChain/{id}/cancel` | Cancelar a ordem atual na cadeia. |
| `POST` | `/V1/orderChain/{id}/hold` | Colocar a ordem em espera. |
| `POST` | `/V1/orderChain/{id}/unhold` | Remover a suspensão da ordem. |
| `POST` | `/V1/orderChain/{id}/emails` | Enviar uma notificação por e-mail de pedido. |
| `POST` | `/V1/orderChain/{id}/comments` | Adicione um comentário ao pedido. |
| `GET` | `/V1/orderChain/{id}/comments` | Recuperar os comentários do pedido. |
| `GET` | `/V1/orderChain/{id}/statuses` | Recupera o status atual do pedido. |

`GET` pontos de extremidade que oferecem suporte à filtragem de faturas, remessas, avisos de crédito e devoluções agora oferecem suporte à filtragem por `order_original_id`. Filtrar por `order_original_id` retorna detalhes sobre toda a cadeia de pedidos, não apenas o pedido único. Um exemplo de terminal que suporta este recurso é `GET /V1/invoices`. <!-- ACCS-1004, ACCS-1005 -->

### Pesquisar a grade da ordem por valores de atributos personalizados

>[!IMPORTANT]
>
>Esse recurso está desativado por padrão. Para ativá-lo, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce ou crie um tíquete de suporte.

Os comerciantes agora podem filtrar a grade de pedidos [!DNL Commerce Admin] pelos valores armazenados em ordem de atributos personalizados. Um filtro de [!UICONTROL **Atributos Personalizados**] está disponível na linha de filtro de grade de ordem.<!-- ACCS-923 -->

### Definir uma origem de inventário nomeada nos itens do carrinho

A nova mutação do GraphQL `setNominatedSourceOnCartItems` atribui uma origem de inventário específica aos itens do carrinho, suportando cenários como retirada na loja (BOPIS) e remessa da loja. A mutação aceita um `cart_id` e uma lista de itens, cada um com um `cart_item_uid` e um `source_code`, e retorna qualquer `rejected_items` com um código de erro estruturado: `UNKNOWN_SOURCE`, `SOURCE_DISABLED`, `NOT_ENOUGH_QTY` ou `SKU_SOURCE_CONFLICT`. Cada SKU em um carrinho é resolvido para uma única fonte nomeada e transmitir uma `source_code` nula ou vazia limpa a indicação. <!-- ACCS-932 -->

### Inscrever-se em um evento para carrinhos que correspondem às regras de lembrete

Um novo evento `observer.reminder_matched_carts` é emitido depois que as regras de lembrete de email executam a lógica correspondente, levando informações sobre os carrinhos que corresponderam. As integrações podem assinar esse evento e encaminhar os dados para um sistema externo, como uma plataforma de marketing, em vez de depender dos emails de lembrete nativos. <!-- CCSAAS-5173 -->

### Suprimir emails transacionais por área ou modelo

Uma nova configuração de [Supressão de Email](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/config/services/email-suppression) ([!UICONTROL **Lojas**] > [!UICONTROL **Configuração**] > [!UICONTROL **Serviços da Adobe**] > [!UICONTROL **Supressão de Email**]) permite que os administradores impeçam [!DNL Commerce] de enviar emails transacionais de forma seletiva. Você pode suprimir emails por área funcional (Conta do Cliente, Order Management, Devoluções, Check-out, Marketing ou B2B) ou por uma lista exata de identificadores de modelo.<!-- ACCS-1025 -->

### Exibir o histórico de modificação de pedidos no Administrador

A página de detalhes do pedido [!DNL Commerce Admin] agora exibe a sequência completa de modificação de um pedido que inclui o pedido original e todos os pedidos filho criados por meio de edições subsequentes. Os comerciantes podem navegar entre ordens, alternar a visibilidade de ordens canceladas e acessar todas as faturas, remessas, avisos de crédito e comentários de ordem associados na exibição de sequência.<!-- ACCS-968 -->

>[!NOTE]
>
>Para ativar esse recurso, entre em contato com o Gerente de sucesso do cliente da Adobe Commerce.

### Exibir ativos sincronizados em [!DNL AEM Assets]

A integração [!DNL AEM Assets] agora inclui uma página [!UICONTROL **Status de Sincronização**] ([!UICONTROL **Lojas**] > [!UICONTROL **AEM Assets**] > [!UICONTROL **Status de Sincronização**]) com uma exibição de lista centrada em ativos de todos os ativos sincronizados, incluindo filtragem, colunas classificáveis, como a data da última sincronização, e detalhes de erros para sincronizações com falha.<!-- ACAP-1246 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Agora, catálogos compartilhados grandes são mais fáceis de gerenciar no Admin, com tempos de carregamento melhorados e probabilidade reduzida de tempos limite. <!-- CCSAAS-4946, CCSAAS-4925, CCSAAS-1245, CCSAAS-1246 -->

* Correção de uma falha na criação de remessa que ocorria ao criar remessas para pedidos que continham produtos configuráveis. <!-- ACCS-1095 -->

* Correção de um problema no [!DNL Commerce Admin] em que o menu de navegação esquerdo podia desaparecer. <!-- ACCS-1035 -->

* Melhora no desempenho da atribuição e do cancelamento de atribuição em catálogos compartilhados. <!-- ACCS-1324, CCSAAS-5177, CCSAAS-5190, CCSAAS-5192 -->

* Desempenho de integração [!DNL AEM Assets] aprimorado. <!-- ACAP-1242 -->

* Correção de um erro que poderia ocorrer ao adicionar uma SKU de produto simples a um produto configurável no [!DNL Commerce Admin]. <!-- ACCS-1132 -->

* Correção de um problema em que a fila de mensagens poderia parar de processar novas mensagens quando acumulava muitos registros desatualizados. <!-- ACCS-1292 -->

* Correção de um problema em que a criação do pedido do administrador falhava com um erro &quot;SKU não disponível no catálogo compartilhado&quot;. <!-- ACCS-1318 -->

* Solução de uma falha que ocorria ao criar ou editar produtos agrupados. <!-- CCSAAS-5211 -->

* Correção de um problema em que o posicionamento da ordem não reservava estoque na origem nomeada para itens que usavam retirada na loja ou entrega na loja. <!-- ACCS-1374 -->

* As taxas personalizadas obsoletas agora são apagadas da resposta de consulta do carrinho. <!-- ACCS-1400 -->

* Solução de um problema na integração [!DNL AEM Assets] em que os atributos da função de ativo do produto perderam dados de localidade durante a exportação do catálogo. <!-- ACCS-1401 -->

* Aviso recebido ao salvar uma integração indicando que [!DNL Dynamic Media] não está habilitado foi aprimorado. <!-- ACAP-1298 -->

* Agora, os campos de nome do evento e alias ficam em minúsculas quando você assina um evento. <!-- CEXT-6164 -->

* Os padrões de regra regex do Webhook agora são validados ao salvar um webhook condicional. <!-- CEXT-6287 -->

>[!ENDSHADEBOX]

## Junho de 2026 - versão #1

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Os itens a seguir foram lançados para ambientes de Produção em 4 de junho de 2026.

>[!BEGINSHADEBOX]

### Adicionar e editar códigos de cupom personalizados no Administrador

Os comerciantes agora podem [criar e editar códigos de cupom personalizados](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#method-3-custom-coupon-codes) diretamente de [!DNL Commerce Admin] nas regras manuais de preços do carrinho. Um novo botão [!UICONTROL **Adicionar cupom personalizado**] está disponível na seção [!UICONTROL **Gerenciar códigos de cupom**] ao editar uma regra de preço de carrinho. <!-- CCSAAS-4508 -->

### Rastrear remessas usando transportadoras padrão e personalizadas

O rastreamento de pedidos agora é confiável para transportadoras padrão e personalizadas no [!DNL Commerce Admin], ajudando os comerciantes a fornecerem experiências consistentes de rastreamento pós-compra. Anteriormente, selecionar uma operadora, como UPS ou FedEx, e aplicar uma ID de rastreamento poderia impedir a exibição do link de rastreamento. Nenhuma ação do comerciante é necessária para restaurar esse comportamento. O suporte para link de rastreamento também está disponível para [operadoras personalizadas](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-reference) criadas com o [!DNL App Builder Integration Starter Kit]. <!-- ACCS-891 -->

### Exibir tipos de entrada de atributo na grade Atributos do Produto

Uma nova coluna [!UICONTROL **Tipo de Atributo**] agora está visível na grade de Atributos de Produto em ([!UICONTROL **Lojas**] > _[!UICONTROL Attributes]_>[!UICONTROL **Produto**]), que exibe o tipo de entrada (como campo de texto, lista suspensa ou sim/não) para cada atributo de produto, incluindo os tipos contribuídos por extensões. Isso facilita a identificação e o gerenciamento de atributos ao trabalhar com conjuntos de atributos grandes. <!-- ACCS-925 -->

### Personalizar o cabeçalho Responder para emails personalizados

Agora os comerciantes podem configurar o cabeçalho [!UICONTROL **Responder para**] usado pelo ponto de extremidade [POST /rest/V1/custom-email/send](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/), para que as respostas dos clientes possam ser encaminhadas a um endereço diferente do remetente. <!-- ACCS-1037 -->

### Exibir preços de camada na página de edição do produto em grandes ambientes de catálogo compartilhado

Os comerciantes com um grande número de catálogos compartilhados agora podem acessar a guia somente leitura [!UICONTROL **Preços da Camada**] na página de edição do produto no [!DNL Commerce Admin]. <!-- CCSAAS-4922 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um problema em que o ponto de extremidade REST do POST `V1/async/custom-email/send` retornava um erro de validação `UnstructuredArray`. O ponto de extremidade assíncrono agora funciona de forma consistente com o ponto de extremidade POST `V1/custom-email/send` síncrono. <!-- ACCS-921 -->

* Correção de um problema em que os atributos serializáveis personalizados em entidades como Empresa eram limpos involuntariamente ao atualizar a entidade por meio do REST sem incluir os atributos personalizados na carga. Os atributos personalizados agora são preservados quando não fornecidos. <!-- ACCS-946 -->

* Correção de um erro &quot;o consumidor não está autorizado&quot; que poderia impedir logons do GraphQL convidado quando o cabeçalho `X-Adobe-Company` estava presente na solicitação. <!-- ACCS-949 -->

* Correção de um problema em que a edição ou exclusão de uma empresa no [!DNL Commerce Admin] poderia falhar com um erro &quot;Nenhuma entidade&quot; após atribuir um cliente à empresa por meio do ponto de extremidade REST PUT `V1/customers/companies`. <!-- ACCS-856 -->

* Solução de um problema com status de grade de ordens de venda obsoletas. <!-- CCSAAS-4915 -->

* Correção de um problema no [!DNL Commerce Admin] em que os arquivos anexados como amostras e links em produtos baixáveis retornavam um erro `404` quando acessados na página de edição do produto. <!-- CCSAAS-4394 -->

* Correção de um erro &quot;Undefined array key &#39;simple_sku&#39;&quot; que poderia ocorrer ao criar uma remessa de um pedido que continha produtos configuráveis. <!-- CCSAAS-4877 -->

* A consulta do GraphQL `guestOrderByToken` agora retorna uma mensagem de erro mais informativa quando chamada com um token malformado, em vez de um erro de servidor interno. <!-- CCSAAS-4921 -->

* A consulta do GraphQL `customer` agora retorna uma mensagem de erro mais informativa quando os pedidos do cliente não podem ser carregados. <!-- ACCS-867 -->

* O ponto de extremidade REST GET `V1/customers/{customerId}` agora retorna o campo de configuração `assistance_allowed`. <!-- USF-4132 -->

>[!ENDSHADEBOX]

## Versão de maio de 2026 #1

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 7 de maio de 2026.

>[!BEGINSHADEBOX]

### Ignorar reCAPTCHA para autenticação OTP programática

Uma nova opção de configuração permite ignorar a validação do reCAPTCHA para a mutação do GraphQL [`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token). Isso habilita workflows de punchout B2B. A troca de senha ocasional (OTP) é iniciada de forma programática sem uma entrada de formulário, tornando desnecessária a validação do reCAPTCHA. Esse recurso se baseia no recurso [logon com código único](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer){target="_blank"} introduzido na versão de março de 2026. A mutação `exchangeOtpForCustomerToken` continua a exigir o reCAPTCHA por padrão quando o reCAPTCHA é habilitado para logon do cliente. Entre em contato com o Gerente de sucesso do cliente da Adobe Commerce para ativar essa opção. <!-- ACCS-850 -->

### Editar ordens parcialmente faturadas

O botão [!UICONTROL **Editar**] agora está disponível na tela [!UICONTROL **Exibição de Pedido**] para pedidos parcialmente faturados, dando aos comerciantes maior flexibilidade para modificar pedidos que ainda estão em andamento. Anteriormente, os pedidos com qualquer fatura não podiam ser editados, mesmo quando itens não faturados permaneciam. Desde que qualquer item no pedido ainda possa ser faturado, o pedido pode ser editado. Os comerciantes com integrações personalizadas que dependam da restrição de edição anterior devem revisar seus workflows. <!-- ACCS-849 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um problema em que o atributo de extensão `stock_item` não era retornado no ponto de extremidade da lista de API REST `GET /V1/products`. A resposta agora corresponde ao contrato de API documentado. <!-- ACCS-819 -->

* Correção de um problema em que os links de redefinição de senha em emails retornavam um erro 404. <!-- ACCS-797 -->

* Desempenho de consulta de histórico de pedidos aprimorado para empresas que usam filtros de intervalo de datas. <!-- ACCS-859 -->

* Correção de um problema em que os usuários da empresa B2B podiam visualizar pedidos de pares de antes que um usuário entrasse na empresa. <!-- ACCS-859 -->

* Solução de problemas de tempo limite de check-out que poderiam afetar o desempenho da API REST ao carregar cotações com `trigger_recollect` habilitado. <!-- CCSAAS-4904 -->

* Correção de problemas de carregamento de página que podem ocorrer após o envio de um pedido no [!DNL Commerce Admin]. <!-- CCSAAS-4413 -->

* Correção de um problema em que pedidos com o mesmo carimbo de data e hora podiam exibir informações desatualizadas do status do pedido na grade da ordem de venda. <!-- CCSAAS-4890 -->

>[!ENDSHADEBOX]

## Abril de 2026 - versão #3

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 27 de abril de 2026.

>[!BEGINSHADEBOX]

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Adição do ponto de extremidade da API REST `GET /V1/order-statuses` para recuperar todos os status de pedido configurados com suas atribuições de estado. <!-- CEXT-6100 -->

* Solução de um problema que fazia com que `custom_attributes` entidades como Pedido, Carrinho, Fatura, Aviso de Crédito e Empresa não fossem exibidas no esquema REST. <!-- CCSAAS-4818 -->

* Correção de erros de processamento de mensagens duplicadas (`MessageLockException`) no consumidor assíncrono de API em massa. <!-- CCSAAS-4805 -->

* Numerar atributos de produto agora é renderizado como filtros de/para intervalo na grade de produtos [!DNL Commerce Admin] quando o atributo está habilitado para opções de filtro. <!-- ACCS-761 -->

* Correção de um problema em que os emails de lembrete de abandono de carrinho não exibiam imagens do produto ao usar o [!DNL AEM Assets]. <!-- ACCS-798 -->

* Correção de um problema em que um erro falso &quot;tamanho máximo de upload&quot; podia aparecer ao adicionar arquivos, amostras ou links a produtos baixáveis. <!-- ACCS-813 -->

* Correção de um problema em que salvar um produto atribuído a vários catálogos compartilhados poderia causar um erro. <!-- ACCS-788 -->

* Correção de um problema em que a consulta do histórico de pedidos podia ser lenta e causar erros de falta de memória no banco de dados para empresas com muitos pedidos. <!-- ACCS-808 -->

* Correção de um problema em que a validação do arquivo de importação podia falhar. <!-- CCSAAS-4364 -->

* A configuração **[!UICONTROL Recently Viewed/Compared Products]** foi removida da seção **[!UICONTROL Catalog]** em **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**, pois não é suportada pelo administrador [!DNL Adobe Commerce as a Cloud Service]. <!-- ACCS-793 -->

>[!ENDSHADEBOX]

## Abril de 2026 - versão #2

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Os itens a seguir foram lançados para ambientes de Produção em 16 de abril de 2026.

>[!BEGINSHADEBOX]

### Implementar totais de cotação personalizados com webhooks

O `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.execute` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) agora está disponível em [!DNL Adobe Commerce as a Cloud Service]. Use-a para implementar modificações personalizadas de totais de cotação por meio da extensibilidade fora do processo. <!-- CEXT-5896 -->

### Regras de lembrete de email reutilizáveis (experimental)

>[!IMPORTANT]
>
>Esse recurso é experimental e deve ser ativado entrando em contato com o Gerente de sucesso do cliente da Adobe Commerce ou criando um tíquete de suporte.

[As regras de lembrete de email](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules#rule-repeatability) agora oferecem suporte a uma configuração de reutilização de regra opcional que permite que a mesma regra seja reaplicada a um cliente depois que a condição de acionador original não se aplicar mais.

Por exemplo, se um cliente abandonar um carrinho, concluir a compra e depois abandonar um novo carrinho, a regra poderá ser acionada novamente. Sem essa configuração, um cliente que limpa o acionador original é excluído permanentemente de correspondências futuras da mesma regra.

### Exibir o relatório de Transações de Serviços de Pagamento

Se você tiver o [[!DNL Payment Services]](https://experienceleague.adobe.com/pt-br/docs/commerce/payment-services/get-started/production) habilitado, a [Interface do Usuário do Painel](../payment-services/payments-home.md) agora estará disponível no [!DNL Commerce Admin], fornecendo acesso ao [Relatório de transações](../payment-services/reporting.md#transactions-report-view) para exibir e gerenciar transações de pagamento. <!-- PAY-6510 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um erro 500 na página Empresas de Atribuição do Catálogo Compartilhado que poderia ocorrer ao usar catálogos compartilhados grandes com a SDK da Interface do Administrador. <!-- CCSAAS-4783 -->

* Correção de um problema em que os clientes da empresa não podiam ver seus próprios pedidos se esses pedidos fossem feitos antes de o cliente ser atribuído à empresa. <!-- ACCS-746 -->

>[!ENDSHADEBOX]

## Abril de 2026

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 1 de abril de 2026.

>[!BEGINSHADEBOX]

### Adicionar arquivos aos produtos

[!DNL Adobe Commerce as a Cloud Service] agora dá suporte a [adição de arquivos a produtos](./product-files.md) usando atributos de produto do tipo arquivo. Você pode carregar arquivos manualmente na página de edição do produto, de forma programática por meio da API REST ou em massa fornecendo URLs externas em CSV. <!-- ACCS-535, ACCS-565 -->

### Verificar o status de assinatura do alerta de preço e estoque por meio do GraphQL

Novas consultas ao GraphQL, [`isSubscribedProductAlertStock`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-stock){target="_blank"} e [`isSubscribedProductAlertPrice`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-price){target="_blank"}, permitem que as vitrines determinem se um comprador já está inscrito no estoque ou alertas de preço de um produto. <!-- ACCS-334 -->

### Criar atributos de produto numéricos que oferecem suporte a valores negativos

Um novo `numeric` [tipo de entrada de atributo de produto](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/product-attributes/attributes-input-types) permite que os comerciantes criem atributos decimais que oferecem suporte a valores negativos. <!-- ACCS-600 -->

### Consultar a configuração do reCAPTCHA para vários formulários em uma solicitação do GraphQL

A consulta [`recaptchaFormConfigs` &#x200B;](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/recaptcha-form-configs) pode retornar detalhes de configuração para vários tipos de formulário em uma única solicitação. <!-- ACCS-628 -->

### Exibir todas as ordens da empresa com uma nova permissão B2B

Uma nova `view_all_company_orders` [função da empresa](https://developer.adobe.com/commerce/webapi/rest/b2b/roles) permite que os clientes da empresa B2B visualizem todos os pedidos dentro da empresa, incluindo pedidos históricos criados por usuários administradores. <!-- ACCS-675 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Agora é possível filtrar os resultados de Pedido e API REST da empresa usando atributos personalizados aplicáveis e cenários compatíveis, como pesquisas de pedido no escopo da empresa. <!-- ACCS-633 -->

* Correção de um erro que poderia aparecer no console do desenvolvedor do navegador. <!-- CCSAAS-4650 -->

* Correção de um erro que poderia ocorrer ao cancelar um pedido de convidado com comentários de pedido. <!-- ACCS-674 -->

* Correção de um erro que poderia ocorrer ao adicionar um produto agrupado com muitos itens associados a uma lista de requisições. <!-- ACCS-627 -->

>[!ENDSHADEBOX]

## Março de 2026 - lançamento #2

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção em 24 de março de 2026.

>[!BEGINSHADEBOX]

### Fazer logon como cliente usando códigos únicos

Agora os administradores podem gerar [códigos únicos](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer) para representação do cliente por meio da [!DNL Commerce Admin] e da API REST. O código único pode ser trocado por um token de acesso do cliente por meio das mutações do GraphQL `generateCustomerToken` ou `exchangeOtpForCustomerToken`, permitindo fluxos de &quot;Logon como Cliente&quot; sem senha para cenários de compras com auxílio do vendedor. <!-- ACCS-404 -->

Para obter orientação sobre como implementar este recurso usando APIs, consulte a documentação da [API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/login-as-customer/) e do [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token).

### Gerenciar contas de cartão-presente por meio da REST API

[Contas de cartão-presente](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/gift-card-accounts/) agora podem ser criadas, atualizadas, excluídas e consultadas por meio da API REST. Além disso, o suporte à importação em massa de JSON está disponível por meio do endpoint `/V1/import/json`, permitindo integrações de terceiros para sincronizar programaticamente cartões-presente. <!-- ACCS-476 -->

### Acionar emails transacionais por meio da API REST

Um novo ponto de extremidade da API REST (`POST /V1/custom-email/send`) permite [acionar emails transacionais](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) sob demanda especificando uma ID de modelo de email, email de destinatário e variáveis de modelo. A API é compatível com matrizes aninhadas como variáveis de modelo para conteúdo de email complexo. <!-- ACCS-325, ACCS-481 -->

### Assine o webhook get-rates de envio fora de processo

O webhook `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` agora está disponível na lista de Webhooks de Administração em [!DNL Adobe Commerce as a Cloud Service]. Use-o para implementar [métodos de envio personalizados](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#shipping-methods). <!-- ACCS-478 -->

### Fazer upload de PDFs e outros arquivos por meio de atributos de produto

Um novo &quot;arquivo&quot; [Tipo de Entrada de Atributo](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/product-attributes/attributes-input-types) permite criar conjuntos de atributos onde você pode carregar arquivos, como PDFs, para produtos individuais. Você pode configurar as extensões de arquivo permitidas e o tamanho máximo de arquivo navegando até [!UICONTROL **Lojas**] > [!UICONTROL **Configuração**] > [!UICONTROL _Catálogo_] > [!UICONTROL **Atributos de Arquivo de Produto**]. <!-- ACCS-535, ACCS-565 -->

### Configurar atributos personalizados da empresa

Agora, os administradores podem gerenciar atributos personalizados da empresa na página Empresa - Editar na [!DNL Commerce Admin]. Os atributos personalizados podem ser configurados, salvos e validados na interface do usuário do Administrador para [!DNL Adobe Commerce as a Cloud Service].

Para configurar atributos personalizados da empresa, navegue até [!UICONTROL **Clientes**] > [!UICONTROL **Empresas**] e selecione uma empresa para abrir a página de edição. Em seguida, selecione a guia [!UICONTROL **Atributos personalizados**] para adicionar novos atributos.
<!-- ACCS-294 -->

### Assinar alertas de preço e estoque por meio do GraphQL

Agora as vitrines EDS funcionam com [alertas de preço e estoque](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/inventory/configuration/product-alerts/alert-setup). <!-- ACCS-334 -->

Além disso, há várias novas mutações do GraphQL para assinar e cancelar a assinatura de alertas de preço e estoque:

+++Novas mutações do GraphQL

```graphql
mutation {
  subscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStockAll {
    success
    message
  }
}
```

```graphql
mutation {
  subscribeProductAlertPrice(input: { sku: "ADB112" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPrice(input: { sku: "ADB115" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPriceAll {
    success
    message
  }
}
```

+++

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* A função da empresa [!UICONTROL Sales] > [!UICONTROL View Orders] agora funciona conforme esperado. <!-- ACCS-604 -->

* O atributo de extensão do cliente `last_login_at` agora está disponível por meio da REST API, permitindo que as integrações recuperem a data de logon mais recente para cada cliente. <!-- ACCS-555 -->

* Correção de um problema com as sugestões do formulário de integração [!DNL AEM Assets]. <!-- ACCS-209 -->

* Correção de um problema em que as ações de atribuição e cancelamento de atribuição em massa da empresa na grade Catálogo compartilhado podiam causar um erro. <!-- CCSAAS-4614 -->

* Correção de um problema em que os preços do carrinho personalizado eram substituídos quando o mesmo produto era adicionado ao carrinho novamente com uma quantidade ou preço personalizado diferente. <!-- ACCS-529 -->

* Os UIDs de item de lista de requisição agora são consistentes com os UIDs de item de carrinho e lista de desejos. <!-- ACCS-349 -->

* Correção do tempo limite da página de edição do produto que poderia ocorrer com catálogos compartilhados grandes. <!-- CCSAAS-4657 -->

* Os pontos de extremidade da API REST GET `/V1/directory/countries` e GET `/V1/directory/countries/:countryId` foram habilitados novamente para integrações de administrador, permitindo que os clientes pesquisem dados válidos de país e região. <!-- ACCS-518 -->

* Correção de um problema de tempo limite que poderia ocorrer na API REST quando um usuário tem um catálogo compartilhado grande. <!-- ACCS-4657 -->

* Correção de um problema em que as empresas B2B bloqueadas ainda podiam adicionar produtos ao carrinho. <!-- ACCS-552 -->

* Se você tiver uma grande quantidade de dados nas grades do Cliente ou da Empresa, os botões de exportação não estarão mais disponíveis para evitar erros. <!-- ACCS-320 -->

* Correção de um problema em que os tamanhos de arquivo anexados não eram exibidos corretamente. <!-- ACCS-566 -->

* Correção de um problema com a criação e exclusão dos tipos de atributos &quot;Arquivo&quot; no [!DNL Commerce Admin]. <!-- ACCS-605, ACCS-606 -->

>[!ENDSHADEBOX]


## Março de 2026 - lançamento #1

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para ambientes de Produção do [!DNL Adobe Commerce as a Cloud Service] em 9 de março de 2026.

>[!BEGINSHADEBOX]

### Ferramentas e tutoriais de codificação do App Builder AI

Agora você pode usar a [Ferramenta de desenvolvimento de codificação de IA](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/){target="_blank"} para criar novos aplicativos [!DNL App Builder] e converter extensões PHP [!DNL Adobe Commerce] existentes em aplicativos [!DNL App Builder]. Os seguintes tutoriais estão disponíveis para demonstrar como usar as ferramentas:

* [Pré-requisitos do tutorial](./tutorials/tutorial-prerequisites.md)
* [Tutorial da extensão de classificações](./tutorials/ratings-extension.md)
* [Tutorial de extensão do método de envio](./tutorials/shipping-method-extension.md)

### Acesse o gerenciamento de aplicativos do App Builder por meio do Administrador

O [!DNL Commerce Admin] agora inclui um item de menu vinculado ao [Gerenciamento de Aplicativos](https://developer.adobe.com/commerce/extensibility/app-management/){target="_blank"}, um shell unificado para gerenciar aplicativos [!DNL App Builder] associados à instância do Commerce. Essa adição é habilitada pela atualização mais recente do SDK da interface do administrador. <!-- CEXT-5755 -->

### Solicitar alteração de limite de criação de entidade

O limite de sites, lojas e visualizações de loja era anteriormente limitado a 50. Agora você pode enviar uma [solicitação de suporte](https://experienceleague.adobe.com/home?lang=pt-BR&support-tab=home#support) para modificar esses limites, se necessário. <!-- ACCS-398 -->

### Personalizar mensagens de autenticação da loja com códigos de erro estruturados

A [`generateCustomerToken` mutação do GraphQL &#x200B;](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token){target="_blank"} agora retorna códigos de erro digitados junto com mensagens de erro, permitindo que as vitrines exibam mensagens de interface do usuário específicas por motivo de falha. Os códigos de erro disponíveis são: `CUSTOMER_MISSING_EMAIL`, `CUSTOMER_MISSING_PASSWORD`, `CUSTOMER_SIGN_IN_INCORRECT_OR_LOCKED`, `CUSTOMER_ACCOUNT_NOT_CONFIRMED` e `CUSTOMER_GENERIC_ERROR`. <!-- ACCS-301 -->

### Enviar lembretes de email automatizados para inatividade do carrinho e da lista de desejos

O [módulo de Lembrete de Email](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules) (`Magento_Reminder`) agora está ativo em [!DNL Adobe Commerce as a Cloud Service]. Ele permite que os comerciantes criem regras automatizadas de lembrete que acionam emails para clientes com base no carrinho e na inatividade da lista de desejos. <!-- CCSAAS-4597 -->

### Assinar o webhook de eventos de exclusão de categoria

O webhook `observer.catalog_category_delete_before` agora está disponível em [!DNL Adobe Commerce as a Cloud Service]. Use-a para executar a lógica antes da exclusão de uma categoria. <!-- CEXT-5862 -->

### Rastrear pedidos de convidados feitos com um email registrado

Uma nova configuração opcional de armazenamento permite que os clientes [rastreiem pedidos de convidados](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-guest#allow-guest-order-access-for-registered-emails) feitos. Isso se aplica se o pedido foi feito usando um endereço de email que corresponde a uma conta de cliente registrada. <!-- ACCS-289 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um problema em que alguns administradores de organização podiam acessar incorretamente instâncias de locatários sem direitos por locatário. <!-- ACCS-335 -->

* Correção de um problema que poderia desconectar um usuário do [!DNL Commerce Admin] ao fazer alterações em um catálogo compartilhado. <!-- ACCS-318 -->

* Correção de um problema que fazia com que alguns campos de webhooks fossem exibidos incorretamente na interface do usuário do [!DNL Commerce Admin]. <!-- CEXT-5874 -->

>[!ENDSHADEBOX]

## Fevereiro de 2026 - versão #2

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para os ambientes de Produção do [!DNL Adobe Commerce as a Cloud Service] em 24 de fevereiro de 2026.

>[!BEGINSHADEBOX]

### Enviar campos de contexto com eventos de comércio

[!DNL Adobe Commerce as a Cloud Service] agora oferece suporte a [campos de contexto](https://developer.adobe.com/commerce/extensibility/events/context-fields) em cargas de evento, permitindo incluir dados que não fazem parte do evento por padrão. <!-- CEXT-5713 -->

### Assinar eventos de salvamento de item de cotação usando um novo webhook

O webhook `observer.sales_quote_item_save_before` agora está disponível em [!DNL Adobe Commerce as a Cloud Service]. Use-a para executar a lógica antes que um item de cotação seja salvo. <!-- ACCS-346 -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um erro que poderia causar problemas de exibição na lista de produtos [!DNL Commerce Admin]. A lista de produtos agora limita o número de catálogos compartilhados exibidos para melhorar o desempenho. <!-- CCSAAS-1242 -->

* Correção de um erro no GraphQL que poderia impedir a adição de cartões-presente personalizáveis ao carrinho. <!-- ACCS-313 -->

>[!ENDSHADEBOX]

## Fevereiro de 2026 - versão #1

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para os ambientes de Produção do [!DNL Adobe Commerce as a Cloud Service] em 10 de fevereiro de 2026.

>[!BEGINSHADEBOX]

### Personalizar métodos de envio e exibir relatórios de administração

Os seguintes aprimoramentos foram feitos no [!DNL Commerce Admin]:

* [cargas de webhook de envio](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#payload) fora de processo aprimoradas para incluir atributos personalizados de endereço de envio. Essa alteração permite que os comerciantes implementem métodos de envio personalizados. <!-- ACCS-235 -->

* Acesso adicionado aos relatórios de Administração, incluindo relatórios de [Clientes](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/start/reporting/customer-reports), [Marketing](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/start/reporting/marketing-reports), [Produtos](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/start/reporting/product-reports) e [Vendas](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/start/reporting/sales-reports). <!-- CCSAAS-3085 -->

>[!NOTE]
>
>Os relatórios não disponíveis em [!DNL Adobe Commerce as a Cloud Service] são rotulados como somente PaaS ([!BADGE PaaS somente]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."}).

### Capturar valores de fatura personalizados por meio da API REST

A API de fatura agora oferece suporte a [valores de captura personalizados](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/order-management/invoices#custom-capture-amounts) usando atributos de extensão. <!-- ACCS-186, ACCS-197, ACCS-143 -->

>[!NOTE]
>
>Devido a restrições legais, o valor de captura personalizado só está disponível na região da América do Norte (NA) e em outras regiões onde a captura excessiva de pagamento é permitida.

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção do filtro Grade de cupons para exibir todos os cupons personalizados criados por meio da API ou por importação. <!-- CCSAAS-4509 -->

* Correção de um problema no [!DNL Storefront Compatibility B2B Package] em que a mutação `setNegotiableQuoteShippingAddress` não salvava endereços inseridos manualmente no catálogo de endereços do cliente, mesmo quando `save_in_address_book` estava definido como `true`. <!-- LYNX-1031 -->

<!-- The above change will also be covered by the B2B changelog published on February 13, 2026. -->

* Solução de um problema em que as imagens do produto não eram exibidas corretamente em [!DNL Edge Delivery Services] devido a valores `no_selection` corrompidos nos atributos personalizados relacionados às funções do ativo. <!-- ACAP-1206 -->

* Solução de um problema que impedia que contas de usuários federados com valores nulos de nome ou sobrenome acessassem o administrador do Commerce. <!-- ACCS-200 -->

* Simplificação da configuração do Seletor de ativos ao fornecer automaticamente IDs de cliente IMS específicas da região. Os comerciantes não precisam mais enviar tíquetes de suporte para configurar o Seletor de ativos para mapear imagens de categoria de produto com ativos. O sistema agora usa automaticamente IDs de clientes IMS dedicadas com base na região do Commerce. <!-- ACCS-175 -->

* Várias melhorias de desempenho e otimização. <!-- CCSAAS-4485, CCSAAS-4497, ACCS-196 -->

>[!ENDSHADEBOX]

## Janeiro de 2026

[!BADGE Produção]{type=Neutral tooltip="Os itens listados estão disponíveis atualmente em Ambientes de produção."}

Os itens a seguir foram lançados para os ambientes de Produção do [!DNL Adobe Commerce as a Cloud Service] em 20 de janeiro de 2026.

>[!BEGINSHADEBOX]

### Drop-ins B2B

As seguintes alterações foram feitas aos componentes de devolução direta B2B:

* [!DNL Commerce Storefront on Edge Delivery Services] agora inclui [componentes B2B](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). Os seguintes menus suspensos B2B agora estão disponíveis:

  * **[Gerenciamento da empresa](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-management/)** - Habilita o gerenciamento de perfis da empresa e permissões com base em funções para vitrines da Adobe Commerce.
  * **[Alternador de empresa](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-switcher/)** - Fornece um componente de interface do usuário para que os usuários alternem entre várias empresas às quais estão associados.
  * **[Ordens de compra](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/purchase-order/)** - Gerencia fluxos de trabalho de ordem de compra, regras de aprovação e histórico de ordens de compra para transações B2B.
  * **[Gerenciamento de cotações](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/quote-management/)** - Habilita cotações negociáveis para clientes B2B com fluxos de trabalho de solicitação de cotação, negociação e aprovação.
  * **[Listas de requisições](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/requisition-list/)** - Fornece ferramentas para criar e gerenciar listas de requisições para compras repetidas e pedidos em massa.

* Lançado o pacote de compatibilidade da vitrine B2B. Este pacote aprimora o esquema do GraphQL B2B [!DNL Adobe Commerce] para ajudar a melhorar o desenvolvimento em sistemas B2B.

<!-- 
* [!DNL Commerce Storefront on Edge Delivery Services] now includes [B2B drop-in components](http://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). For a complete list of available B2B drop-in blocks, refer to the [storefront documentation](http://experienceleague.adobe.com/en/tools/commerce-storefront/merchants/b2b-commerce-blocks/).

* Released the [B2B Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility-b2b/). This package enhances the [!DNL Adobe Commerce] B2B GraphQL schema to help improve development on B2B systems. 
-->

### Links clicáveis para rastreadores de envio externos

Transforme os números de rastreamento de remessa incluídos nos emails do comprador de texto sem formatação em links clicáveis ao [habilitar as URLs de Rastreamento Personalizado](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/delivery/shipping-settings#shipment-tracking-urls). Este recurso é suportado para USPS, UPS, FedEx e DHL. <!-- See PR #716 in commerce-admin -->

### Suporte corporativo ao Google reCAPTCHA

[!DNL Adobe Commerce as a Cloud Service] vitrines agora oferecem suporte a [reCAPTCHA Enterprise](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/security/captcha/security-google-recaptcha-enterprise). Esse recurso oferece proteção avançada de bot usando análise de risco adaptável e aprendizado de máquina para distinguir com precisão os usuários humanos dos bots automatizados. Ele fortalece a segurança do site, previne atividades fraudulentas e reduz o spam e o abuso para manter uma experiência de compra confiável. <!-- CCSAAS-4242 -->

### Acesso de administrador específico à instância

Agora você pode [atribuir acesso](./user-management.md#add-users) aos usuários a instâncias [!DNL Adobe Commerce as a Cloud Service] individuais na Admin Console. <!-- CCSAAS-4337 -->
<!-- See PR #332 -->

### Observabilidade

Ao usar o [!DNL App Builder], você pode obter maior visibilidade da instância do [!DNL Adobe Commerce as a Cloud Service] com a [observabilidade do OpenTelemetry](https://developer.adobe.com/commerce/extensibility/observability/), agora disponível automaticamente. O OpenTelemetry fornece métricas, registros e rastreamentos para ajudá-lo a monitorar o desempenho, solucionar problemas com mais rapidez e otimizar sua loja. Esse recurso permite insights proativos sobre a integridade do sistema e melhora a confiabilidade para seus clientes.

>[!NOTE]
>
>A observabilidade de OpenTelemetry requer o uso de [!DNL App Builder] ou outras ofertas de extensibilidade fora de processo (OOPE).

### Camada de preços para regras de preço de catálogo

Agora você pode combinar descontos de preço em camadas com descontos de regra de catálogo usando [regras de preço de catálogo](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/products/pricing/product-price-tier#enable-tier-pricing-for-catalog-price-rules). Esse aprimoramento permite criar estratégias de preços mais dinâmicas e competitivas, recompensando compras em massa e aplicando descontos promocionais ao mesmo tempo. O resultado é maior flexibilidade para atrair clientes, aumentar o valor do pedido e gerar conversões.<!-- See PR #708 in commerce-admin -->

### Melhorias e correções de erros

Os seguintes aprimoramentos, otimizações e correções de erros selecionados estão incluídos nesta versão:

* Correção de um erro que poderia ocorrer ao carregar um arquivo para S3. <!-- CCSAAS-4189 -->

* Correção de um erro `User is not entitled to access this instance` que poderia ocorrer ao fazer logon no Administrador do Commerce ou acessar a API REST. <!-- CCSAAS-4324 -->

* Correção de um erro que ocorria ao pré-visualizar ou enfileirar um informativo na grade Modelo de informativo. <!-- CCSAAS-4398 -->

* Correção de um erro de `404` que ocorria ao clicar no botão [!UICONTROL **Recarregar Dados**] no painel Administrador. <!-- CCSAAS-4468 -->

* Solução de um problema em que os atributos personalizados de produto não eram atualizados por meio da REST API quando [!DNL AEM Assets integration] era habilitado e o produto tinha imagens. <!-- ACAP-1178 -->

* Várias melhorias de desempenho e otimização.
<!-- CCSAAS-4255 -->
<!-- CCSAAS-4233 -->
<!-- CCSAAS-4220 -->
<!-- CCSAAS-4252 -->
<!-- CCSAAS-4330 -->
<!-- CCSAAS-3669 -->
<!-- CCSAAS-4462 -->

>[!ENDSHADEBOX]

## Novembro de 2025

>[!BEGINSHADEBOX]

### Aprimoramentos

* [Gerenciamento de usuários](./user-management.md) — Alteração da função de **Administrador de Produtos** no Admin Console para atualizar automaticamente o acesso de usuários ao Administrador do Commerce. <!-- CCSAAS-3012 -->

* Adicionada a capacidade de carregar e recuperar anexos de cotações negociáveis, bem como arquivos e imagens associados a clientes e endereços de clientes no Amazon S3 usando URLs pré-assinadas no [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/) e [REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads/). Com REST, você também pode carregar imagens de categoria. <!-- CCSAAS-3250 -->

* Adicionados os pontos de extremidade `POST /V1/customers` e `PUT /V1/customers/{customerId}` à [API REST](https://developer.adobe.com/commerce/webapi/rest/reference/) para criar e atualizar clientes. Esses endpoints exigem autorização IMS. <!-- CCSAAS-3112 -->

* Adicionada a [`exchangeOtpForCustomerToken` mutação](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token), que requer um endereço de email do comprador e uma senha ocasional (OTP), e recebe um token de cliente em troca. Normalmente, essa mutação é usada em cenários em que um cliente precisa se autenticar usando um OTP enviado para seu email ou telefone.

* Se um endereço definido na tela de configuração [!UICONTROL **Armazenar Endereços de Email**] no Administrador contiver um valor que termina com `example.com`, a Commerce não enviará emails para esse endereço. Em vez disso, o sistema registra que o email não foi enviado.  <!-- CCSAAS-3533 -->

#### Atributos de ordem personalizados

* Os usuários administradores agora podem exibir e editar [atributos de pedido personalizados](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/order-management/orders/order-processing#custom-order-attributes) diretamente nas telas Exibir, Editar e Criar Pedido no painel Administrador. Esse aprimoramento melhora o gerenciamento de dados de pedidos personalizados criados via GraphQL. <!-- CEXT-5044 -->

>[!ENDSHADEBOX]
