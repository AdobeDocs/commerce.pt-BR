---
title: Instalar o [!DNL Payment Services] para o Check-out de Hyvä
description: Instale e configure o módulo de compatibilidade do Payment Services para o Hyvä Checkout.
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="Somente PaaS" type="Informative" url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: c6d8e4ba578069e1b3ed22100aa81233d92bdfd4
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 1%
---

# Instalar o [!DNL Payment Services] para o Check-out de Hyvä

Instale o módulo de compatibilidade [!DNL Payment Services] para usar o [!DNL Payment Services] com o Check-out Hyvä em [!DNL Adobe Commerce] na nuvem, no local ou [!DNL Magento Open Source].

## Requisitos

| Componente | Versão necessária |
| --- | --- |
| [!DNL Adobe Commerce] ou [!DNL Magento Open Source] | 2.4.6 ou posterior |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0 ou posterior |
| Check-out da Hyvä | 1.3.6 ou posterior |
| PHP | Uma versão compatível com a versão instalada do Commerce |

Antes de instalar o módulo de compatibilidade:

* [Instalar [!DNL Payment Services]](install.md), concluir [integração](onboard.md) e [configurar a extensão](configure-admin.md).
* Verifique se o Check-out do Hyvä está ativo.
* Verifique se você tem acesso do Composer aos repositórios Magento e Hyvä.

## Instalar o módulo

Execute os seguintes comandos na raiz do projeto do Commerce.

Para [!DNL Adobe Commerce] na infraestrutura em nuvem, incorpore essas alterações no fluxo de trabalho de compilação e implantação do seu projeto. Consulte [Instalar a [!DNL Payment Services] extensão](install.md) para obter as convenções de instalação local e na nuvem.

1. Instale o pacote:

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. Habilite o módulo e atualize o banco de dados:

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. Somente no modo de produção, compile a injeção de dependência e implante conteúdo estático:

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   Substitua `en_GB` pela localidade ou localidades usadas pela sua implantação.

1. Limpe o cache:

   ```bash
   bin/magento cache:clean
   ```

## Configurar métodos de pagamento

1. Na barra lateral _Admin_, vá para **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. No painel esquerdo, expanda **[!UICONTROL Sales]** e escolha **[!UICONTROL Payment Methods]**.
1. Expanda **[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]** e, em seguida, **[!UICONTROL Payment Services]**.
1. Configure os métodos de pagamento e as disposições que deseja oferecer na página do produto, no minicarrinho e na página do carrinho. Consulte [Pagamento do Apple](configure-admin.md#apple-pay), [Pagamento do Google](configure-admin.md#google-pay) e [Botões de pagamento do PayPal](configure-admin.md#paypal-payment-buttons), incluindo Pagar Mais Tarde e Venmo.
1. Clique em **[!UICONTROL Save Config]** para salvar suas alterações.
1. Navegue até **[!UICONTROL System]** > **[!UICONTROL Cache Management]** e clique em **[!UICONTROL Flush Cache]** para atualizar todos os caches inválidos.

Você também pode ajustar **[!UICONTROL Hyvä Checkout Messages]**, se necessário. Por padrão, todas as mensagens são ativadas e a duração da mensagem é de 5 segundos.

## Disponibilidade e limitações

* O Fastlane não é compatível com os módulos de compatibilidade Hyvä e é automaticamente oculto do Check-out Hyvä.
* Os botões da carteira são exibidos somente quando o dispositivo, o navegador, o país e a carteira do comprador são qualificados.
* O Apple Pay exige a verificação de cada domínio em que seus botões são usados. Consulte [Configuração de pagamento do Apple](configure-admin.md#apple-pay).

Para validar a configuração de pagamento, consulte [Testar e validar](test-validate.md).
