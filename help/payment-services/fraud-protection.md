---
title: Proteção contra fraude Signifyd
description: Habilite a proteção automatizada contra fraudes para [!DNL Payment Services] com Signifyd.
role: Admin, User
level: Intermediate
feature: Payments, Checkout, Configuration, Security, Paas, Saas
exl-id: 440296bb-a6ff-408b-8195-3027916e4f84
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 0%
---
# Proteção contra fraude Signifyd

Você pode habilitar a proteção automatizada contra fraude para [!DNL Payment Services] com a [extensão Signifyd](https://commercemarketplace.adobe.com/signifyd-module-connect.html).

O Adobe Commerce é compatível com o Signifyd versões 5.4.0 e mais recentes. [!DNL Payment Services] dá suporte a fluxos Signifyd de pré-autenticação e pós-autenticação.

A integração Signifyd/[!DNL Payment Services] fornece cobertura para cartões de crédito, cartões de débito, cartões com cofre, check-out por meio do Admin e métodos de pagamento PayPal e Apple. Embora alguns detalhes das transações não sejam compartilhados entre os Serviços de Pagamento e a Signifyd, a Signifyd fornece uma cobertura de risco abrangente para todos os métodos de pagamento, garantindo um alto nível de proteção.

>[!CAUTION]
>
> [Fastlane](payments-options.md#fastlane-button) não é compatível com Signifyd.

Para saber mais sobre como instalar e configurar a extensão, consulte a [documentação do Signifyd](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#downloadandinstallingmagento2extension).

## Integração

Comunique-se diretamente com Signifyd para integrar a extensão para uso com [!DNL Payment Services]—não há necessidade de configuração [!DNL Payment Services]. Depois de instalada, é possível configurar a extensão Signifyd no Admin. Signifyd gerencia qualquer suporte relacionado a esta extensão.

Ao integrar com o Signifyd, você deve:

1. Contate Signifyd para configurar uma nova conta.
1. Por padrão, Signifyd é [&#128279;](https://github.com/signifyd/magento2/blob/main/docs/RESTRICT-PAYMENTS.md) para garantir que Signifyd não acione outras opções de pagamento não compatíveis no momento. Se quiser restringir um método de pagamento específico, faça alterações.
1. Confirme com a Signifyd que o PayPal não rejeitará pedidos, por meio da configuração de proteção contra fraude do comerciante no PayPal, que pode ser aprovada pela Signifyd.
1. Habilite a extensão Signifyd para ser compatível com [!DNL Payment Services]:
   * Ao usar [!DNL Payment Services] no modo _Live_, Signifyd deve estar no modo de Produção.
   * Ao usar [!DNL Payment Services] no modo _Sandbox_, Signifyd deve estar no modo de Teste.

## Configuração

Como Signifyd executa alguma ação em seus pedidos, é necessário configurar a extensão para que se comporte adequadamente com base na ação de pagamento definida para [!DNL Payment Services].

Estas opções de configuração não são compatíveis com os Serviços de pagamento e a integração com o Signifyd:

* Quando [!DNL Payment Services] é configurado com a ação de pagamento _and_ de `Authorize`, Signifyd está no modo `PostAuth` com a opção _[!UICONTROL Decline Guarantees]_&#x200B;definida como **Criar memorando de crédito**.

  Motivo: [!DNL Payment Services] cria uma transação de autorização que Signifyd então tenta reembolsar.


* [!DNL Payment Services] está configurado com a ação de pagamento _de `Authorize and Capture` e_ Signifyd está no modo `PostAuth` com a opção _[!UICONTROL Decline Guarantees]_&#x200B;definida como **Cancelar ordem**.

  Motivo: [!DNL Payment Services] cria uma transação de captura que Signifyd então tenta anular.


Consulte a documentação do Signifyd para obter informações sobre [como configurar a extensão](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#configuringmagento2extension).

Consulte a documentação do Signifyd para [saber mais sobre os fluxos de trabalho de pedido](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#howmagento2works).
