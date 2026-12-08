---
title: Testar e validar
description: O teste e a validação ajudam a garantir que as funções do [!DNL Payment Services] funcionem conforme o esperado e forneçam as melhores opções de pagamento para seus clientes
exl-id: 95b4615e-73b0-41e8-83e2-e65a0b22f10f
feature: Payments, Checkout, Paas, Saas
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 0%
---
# Testar e validar

Antes de expor o [!DNL Payment Services] for [!DNL Adobe Commerce] e o [!DNL Magento Open Source] aos seus compradores, é uma boa ideia testar em seu ambiente de sandbox as _and_ em produção. O teste e a validação ajudam a garantir que as funções do [!DNL Payment Services] funcionem conforme o esperado e forneçam as melhores opções de pagamento para sua loja e seus clientes.

## Teste em ambiente de sandbox

Testar o [!DNL Payment Services] em um ambiente de sandbox é uma etapa de validação importante, embora seja um ambiente simulado conectado somente à sandbox do PayPal, não aos bancos e comerciantes reais.

1. Conclua um check-out bem-sucedido de sua loja, com [Campos de Cartão de Crédito](payments-options.md#credit-card-fields) ou com qualquer um dos [botões de pagamento do PayPal](payments-options.md#paypal-payment-buttons). Consulte [Testando credenciais](#testing-credentials) para obter mais informações sobre como usar cartões de crédito falsos para testes.
1. Capturar (quando sua ação de pagamento for [definida como `Authorize and Capture`](production.md#set-payment-services-as-payment-method)), [reembolsar](refunds.md) ou [anular](voids.md) a ordem concluída.

Você também pode [criar uma fatura](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/order-management/invoices#create-an-invoice){target="_blank"} para um pedido, se sua ação de pagamento estiver definida como `Authorize` em vez de `Authorize and Capture`.

1. Em 24-48 horas, exiba a transação e outras informações no [Relatório de pagamentos](payouts.md).

1. Veja detalhes do pedido no [Relatório de status do pagamento do pedido](order-payment-status.md).

### Testar em ambientes de desenvolvimento locais

Testar métodos de pagamento PayPal, PayLater e Venmo em ambientes de desenvolvimento locais requer que seu ambiente seja acessível pela Internet. Estes métodos de pagamento usam um [retorno de chamada de envio do lado do servidor](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module) que requer que o PayPal se comunique com sua instância do Commerce para recuperar as opções de envio e calcular os totais.

>[!INFO]
>
>Para garantir resultados precisos, sempre teste com um URL acessível. Se você não usar um URL acessível pela Internet, o retorno de chamada de envio não poderá funcionar, o que resultará em um fluxo de check-out diferente do fluxo de produção.

Para expor seu ambiente local:

1. Use um serviço de túnel como o [ngrok](https://ngrok.com/) para criar uma URL acessível publicamente para o seu ambiente local.

1. Para corresponder ao URL ngrok, atualize sua configuração de URL base do Commerce:

   ```bash
   bin/magento config:set web/unsecure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento config:set web/secure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento cache:flush
   ```

1. Conclua seus testes com os métodos de pagamento PayPal, PayLater ou Venmo.

1. Restaure a configuração original do URL básico quando o teste estiver concluído.

Se o tempo de resposta do endpoint for superior a 5 segundos, o PayPal exibirá uma mensagem de erro na janela pop-up.

#### Desenvolvimento local do Apple Pay

O Apple Pay requer configuração adicional para desenvolvimento local. O Apple Pay usa o registro de domínio para verificar se seu site está autorizado a aceitar pagamentos do Apple Pay. Isso significa que o Apple deve ser capaz de acessar seu domínio para validar um arquivo de verificação de domínio em `/.well-known/apple-developer-merchantid-domain-association`.

Para o desenvolvimento local, seu ambiente deve atender aos seguintes requisitos:

* **Acessível publicamente**, o Apple deve ser capaz de acessar seu domínio pela Internet.
* **Protocolo HTTPS**, o Apple Pay somente funciona em conexões seguras.

Usar um serviço de túnel como [ngrok](https://ngrok.com/) satisfaz ambos os requisitos. Após configurar o ngrok conforme descrito acima, [registre seu domínio de sandbox](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains) com o PayPal usando a URL **ngrok**.

### Testando credenciais

Ao testar e validar sua sandbox, você deve usar números de cartão de crédito falsos para não criar encargos reais para uma conta de cartão de crédito existente.

Use o Gerador de Cartão de Crédito do PayPal para [gerar informações de cartão de crédito aleatórias](https://developer.paypal.com/credit-card-number-generator) para testes.

Para testar o Apple Pay no modo de sandbox:

* Crie uma [conta de testador de sandbox da Apple](https://developer.apple.com/apple-pay/sandbox-testing/#create-a-sandbox-tester-account), completa com informações falsas sobre cartão de crédito e cobrança.
* [Registre seus domínios de sandbox](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains).

>[!NOTE]
>
>O processamento de pagamento de sandbox do PayPal às vezes é lento e o serviço pode ocasionalmente falhar. Essa situação não é uma indicação da velocidade e da eficiência do processamento de pagamento de produtos em tempo real.

## Teste em produção

É altamente recomendável testar [!DNL Payment Services] na produção com cartões de crédito e bancos reais antes de expor essa funcionalidade aos compradores. Embora o teste de [!DNL Payment Services] na sandbox seja importante, o teste em produção é o método mais confiável para garantir que [!DNL Payment Services] funcione conforme esperado.

Você pode testar [!DNL Payment Services] na produção usando um dos seguintes métodos:

* Escolha um horário em que você saiba que os compradores não estão fazendo pedidos.
* Use uma loja na web que esteja temporariamente inacessível aos compradores, mas que esteja acessível a você para testes.

Conclua seus testes de produção com cartões de crédito reais e contas do PayPal, testando todo o ciclo de vida de um pagamento, incluindo captura e reembolso. Concluir todo o fluxo de pagamento e check-out durante os testes fornece a imagem mais clara de como a funcionalidade do [!DNL Payment Services] funcionará quando os compradores ao vivo estiverem usando-a.

Certifique-se de verificar se as informações exibidas nos extratos bancários dos métodos de pagamento usados no teste de produção estão corretas e esperadas (incluindo a descrição da sua empresa).

### Testar pagamento do Apple na produção

Para testar o Apple Pay no modo de produção, você deve [registrar os domínios de produção](https://developer.paypal.com/v5/apple-pay/integrate#register-your-live-domain-on-paypal).
