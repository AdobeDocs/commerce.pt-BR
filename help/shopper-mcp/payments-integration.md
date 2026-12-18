---
title: Configurar [!DNL Google Pay]
description: Aceite [!DNL Google Pay] por meio do Servidor MCP do Comprador com [!DNL Payment Services], incluindo o fluxo de pagamento, os componentes que você implementa e o código de exemplo.
role: Admin, Developer
feature: Storefront, Integration, Payments
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 0%
---

# Configurar [!DNL Google Pay]

Os compradores podem pagar com [!DNL Google Pay] em uma interface da Web ou de chat, ou por meio de um agente que atue em seu nome. O Servidor MCP do Comprador lida com o lado Commerce do pagamento. Seu aplicativo coleta o token [!DNL Google Pay], aprova com [!DNL PayPal] e faz o pedido.

>[!NOTE]
>
>As ferramentas de check-out e pagamento estão em [acesso antecipado](early-access.md). O [!DNL Google Pay] pelo Servidor MCP do Comprador está disponível para [!DNL Adobe Commerce] na infraestrutura em nuvem ou no local e [!DNL Adobe Commerce as a Cloud Service], somente na América do Norte (NA), União Europeia (UE), Reino Unido (RU), Cingapura (SG) e Austrália (AU). Ainda não está disponível na Índia (IN) e no Japão (JP).

## Pré-requisitos {#prerequisites}

- [[!DNL Payment Services]](/help/payment-services/guide-overview.md) está integrado, com [[!DNL Google Pay]](/help/payment-services/payments-options.md#google-pay-button) habilitado.
- A ação de pagamento [!DNL Google Pay] está definida como **[!UICONTROL Authorize]** ou **[!UICONTROL Authorize and Capture]** (**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**>**[!UICONTROL Payment Methods]**>_[!UICONTROL [!DNL Payment Services]]_ > _[!UICONTROL Google Pay]_). Consulte [Configurar [!DNL Google Pay]](/help/payment-services/configure-admin.md#google-pay).
- Você é responsável por estar em conformidade com os Termos de Serviço da API do [!DNL Google Pay], a Política de Uso Aceitável e as diretrizes da marca.
- A página de check-out é distribuída por HTTPS.

## Fornecido pelo servidor MCP do consumidor {#provided}

| Ferramenta | Usar |
| --- | --- |
| `get_payment_configuration` | [!DNL PayPal] ID do cliente, ID do comerciante e ambiente |
| `get_cart` | Total do carrinho; confirma se os endereços e o envio estão definidos |
| `create_payment_order` | Cria a ordem de pagamento. Retorna a ID da ordem [!DNL PayPal] e a ID da ordem de pagamentos |
| `set_payment_method` | Define [!DNL Google Pay] como o método de pagamento do carrinho |
| `place_order` | Insere o pedido. A Commerce autoriza ou captura o pagamento |

Para obter detalhes sobre cada ferramenta, consulte a [Referência das ferramentas](tools-reference.md#checkout).

## O que você implementa {#implement}

| Componente | Finalidade |
| --- | --- |
| Configuração de [!DNL Google Pay] | Chame [!DNL PayPal] `GetGooglePayConfig` para obter as configurações de gateway para a solicitação [!DNL Google Pay] |
| Coleção de tokens | Web: botão [!DNL Google Pay] e folha de pagamento. Agent: a plataforma de agente retorna `paymentMethodData` |
| Aprovação de pagamento | Chame [!DNL PayPal] `ApproveGooglePayPayment` para anexar o token à ordem [!DNL PayPal] |
| Liquidação | Execute as etapas de pagamento em ordem, no código do aplicativo |

## Fluxo de pagamento {#payment-flow}

1. Defina o endereço de entrega, o endereço de faturamento e o método de entrega no carrinho. Consulte [Pedido de chamada para check-out de convidado](tools-reference.md#guest-checkout).
1. Crie a solicitação [!DNL Google Pay]: chame `get_payment_configuration`, então [!DNL PayPal] `GetGooglePayConfig`, com o carrinho total de `get_cart` como o preço final (`totalPriceStatus: FINAL`).
1. Colete o token [!DNL Google Pay] do comprador (`paymentMethodData`). Na Web, mostrar o botão [!DNL Google Pay] somente quando `isReadyToPay` tiver êxito.
1. Ligue para `create_payment_order`.
1. Chame [!DNL PayPal] `ApproveGooglePayPayment` com o token e a ID do pedido [!DNL PayPal].
1. Chame `set_payment_method` com ambas as IDs de pedido.
1. Ligue para `place_order` e retorne o número do pedido.

>[!IMPORTANT]
>
>Pare no primeiro erro. Não repita as etapas 4 a 7 automaticamente, pois cada etapa cria ou altera um pagamento.

## Gerenciamento de segurança e pagamento {#security}

- Enviar o token [!DNL Google Pay] somente para [!DNL PayPal]. Não o registre ou transmita para um modelo de idioma.
- Execute o acordo no código do aplicativo, não como chamadas de ferramenta escolhidas por um modelo de linguagem.
- Identificador 3D Seguro quando [!DNL PayPal] retorna `PAYER_ACTION_REQUIRED`. Os exemplos não abrangem isso.

## Testes {#testing}

- Use a sandbox [!DNL PayPal]. [!DNL Google Pay] é executado no modo `TEST`. Consulte [Teste de sandbox](/help/payment-services/sandbox.md).
- Use os cartões de teste [!DNL Google Pay] de [!DNL PayPal], por exemplo Visa `4566 2015 6284 9481`.
- Os navegadores permitem `http://localhost` para testes locais.

## Exemplo de código {#example-code}

`call_tool(name, args)` é sua chamada de cliente MCP e retorna o resultado JSON analisado. Os agentes ignoram o exemplo do navegador e passam `paymentMethodData` da plataforma de agente para `settle_google_pay`.

### Servidor (Python) {#server-python}

```python
import httpx

METHOD = "payment_services_paypal_google_pay"
PAYPAL = {"sandbox": "https://www.sandbox.paypal.com", "production": "https://www.paypal.com"}
GOOGLE_ENV = {"sandbox": "TEST", "production": "PRODUCTION"}

GET_CONFIG = """
query getGooglePayConfig($clientId: String!, $merchantId: [String]!,
                         $merchantOrigin: String!) {
  googlePayConfig(clientId: $clientId, merchantId: $merchantId,
                  merchantOrigin: $merchantOrigin) {
    isEligible apiVersion apiVersionMinor countryCode
    allowedPaymentMethods {
      type
      parameters { allowedAuthMethods allowedCardNetworks billingAddressRequired
                   assuranceDetailsRequired billingAddressParameters { format } }
      tokenizationSpecification { type parameters { gateway gatewayMerchantId } }
    }
    merchantInfo { merchantOrigin merchantId }
  }
}"""

APPROVE = """
mutation ApproveGooglePayPayment($paymentMethodData: GooglePayPaymentMethodData!,
    $orderID: String!, $clientID: String!, $productFlow: String) {
  approveGooglePayPayment(paymentMethodData: $paymentMethodData, orderID: $orderID,
    clientID: $clientID, productFlow: $productFlow)
}"""


async def paypal(env, operation, query, variables):
    async with httpx.AsyncClient(timeout=10) as http:
        resp = await http.post(f"{PAYPAL[env]}/graphql?{operation}",
                               json={"query": query, "variables": variables},
                               headers={"x-app-name": "sdk-googlepay"})
    body = resp.json()
    if body.get("errors"):
        raise RuntimeError(f"{operation}: {body['errors'][0].get('message')}")
    return body["data"]


async def merchant(call_tool):
    config = await call_tool("get_payment_configuration", {"location": "CHECKOUT"})
    m = next(m for m in config["methods"] if m["code"] == METHOD)
    return m["provider_config"], m.get("environment") or "sandbox"


async def google_pay_request(call_tool, cart_id, origin):
    provider, env = await merchant(call_tool)
    gp = (await paypal(env, "GetGooglePayConfig", GET_CONFIG, {
        "clientId": provider["client_id"],
        "merchantId": [provider["merchant_id"]],
        "merchantOrigin": origin,  # e.g. "shop.example.com"
    }))["googlePayConfig"]
    if not gp["isEligible"]:
        raise RuntimeError("Merchant is not eligible for Google Pay")

    cart = (await call_tool("get_cart", {"cart_id": cart_id}))["data"]["cart"]
    total = cart["prices"]["grand_total"]
    return {
        "environment": GOOGLE_ENV[env],
        "apiVersion": gp["apiVersion"],
        "apiVersionMinor": gp["apiVersionMinor"],
        "allowedPaymentMethods": gp["allowedPaymentMethods"],
        "merchantInfo": gp["merchantInfo"],
        "transactionInfo": {
            "totalPriceStatus": "FINAL",
            "totalPrice": f"{total['value']:.2f}",
            "currencyCode": total["currency"],
            "countryCode": gp["countryCode"],
        },
    }


async def settle_google_pay(call_tool, cart_id, payment_method_data):
    provider, env = await merchant(call_tool)

    order = await call_tool("create_payment_order", {
        "cart_id": cart_id, "method_code": METHOD,
        "payment_source": "googlepay", "location": "CHECKOUT",
    })

    await paypal(env, "ApproveGooglePayPayment", APPROVE, {
        "paymentMethodData": payment_method_data,
        "orderID": order["id"],
        "clientID": provider["client_id"],
        "productFlow": "CUSTOM_DIGITAL_WALLET",
    })

    await call_tool("set_payment_method", {
        "cart_id": cart_id,
        "payment_method": {"code": METHOD, METHOD: {
            "payments_order_id": order["mp_order_id"],
            "paypal_order_id": order["id"],
            "payment_source": "googlepay",
        }},
    })

    placed = await call_tool("place_order", {"cart_id": cart_id})
    return {"order_number": placed["number"]}
```

### Navegador {#browser}

```html
<div id="google-pay"></div>
<script src="https://pay.google.com/gp/p/js/pay.js"></script>
<script>
async function post(url, body) {
  const res = await fetch(url, { method: 'POST',
    headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
  return res.json();
}

async function showGooglePay(cartId) {
  const req = await post('/payments/google-pay/request', { cart_id: cartId });
  const client = new google.payments.api.PaymentsClient({ environment: req.environment });
  const base = { apiVersion: req.apiVersion, apiVersionMinor: req.apiVersionMinor,
                 allowedPaymentMethods: req.allowedPaymentMethods };

  if (!(await client.isReadyToPay(base)).result) return;

  document.getElementById('google-pay').appendChild(client.createButton({
    buttonType: 'pay',
    allowedPaymentMethods: req.allowedPaymentMethods,
    onClick: async () => {
      const data = await client.loadPaymentData({ ...base,
        merchantInfo: req.merchantInfo, transactionInfo: req.transactionInfo });
      const res = await post('/payments/google-pay/complete',
        { cart_id: cartId, payment_method_data: data.paymentMethodData });
      alert(`Order #${res.order_number} placed`);
    },
  }));
}
</script>
```
