---
title: Compatibilidade para [!DNL Payment Services]
description: Saiba se o [!DNL Payment Services] está disponível em seu país e sua compatibilidade com a versão do Adobe Commerce.
role: User
level: Intermediate
feature: Payments, Checkout, Paas, Saas
exl-id: 4bef8429-5053-424d-806a-9e8b96295b1b
TQID: 'https://experienceleague.adobe.com/UUD0IiEiwh0sZKMkclOJtoC2bKYcmDN3WAWD16mfad4'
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '533'
ht-degree: 0%
---
# Compatibilidade para [!DNL Payment Services]

[!DNL Payment Services] está disponível para [!DNL Adobe Commerce as a Cloud Service], todas as versões do [!DNL Adobe Commerce on Cloud] com suporte no local e o Magento Open Source. Consulte a página [Política de ciclo de vida](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/release/planning/lifecycle-policy) para obter informações específicas da versão.

## Pré-requisitos

Para usar o [!DNL Payment Services], será necessário conectar sua instância do Commerce primeiro. **Você só executa esta conexão uma vez**.

1. Se não tiver certeza se sua instância está conectada, navegue até **Sistema** > Serviços > **Commerce Services Connector** para exibir suas chaves de API e detalhes do Identificador SaaS. Se esses valores estiverem presentes, sua instância será conectada.

1. Se ainda precisar conectar sua instância, exiba as instruções na página [Commerce Services Connector](../landing/saas.md).

   >[!TIP]
   >
   > Consulte nosso vídeo tutorial do [Adobe Commerce Services Connector](https://experienceleague.adobe.com/pt-br/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector) para obter mais informações.

1. Se você já tiver conectado sua instância, navegue até a página [integração](onboard.md) para obter as próximas etapas.

>[!IMPORTANT]
>
> Todos os comerciantes qualificados para [!DNL Payment Services] podem usar **um espaço de dados de produção** e **dois espaços de dados de teste**.

## Compatibilidade com Hyvä

Os módulos de compatibilidade estão disponíveis para Temas Hyvä e Check-out Hyvä em [!DNL Adobe Commerce] e [!DNL Magento Open Source]. Consulte [Requisitos de temas Hyvä](hyva-themes.md#requirements) e [Requisitos de check-out Hyvä](hyva-checkout.md#requirements) para obter as versões e os pré-requisitos compatíveis.

## Experiência [!DNL Payment Services] padrão e avançada

O [!DNL Payment Services] fornece opções de pagamento **Padrão** (Check-out Expresso) e **Avançado** (com suporte total) e fluxos de integração, dependendo do país em que você opera.

>[!NOTE]
>
> [!DNL Payment Services] fornece [recursos de Check-out Expresso](../payment-services/payments-options.md) (subconjunto de opções de pagamentos) para outros [países disponíveis durante a integração](../payment-services/production.md#complete-merchant-onboarding).

### Qual é a opção [!DNL Payment Services] certa para você?

>[!VIDEO](https://video.tv.adobe.com/v/3447923?captions=por_br)

Consulte [Conectar](connect.md) para obter mais informações sobre como configurar sua extensão do [!DNL Payment Services].

>[!BEGINTABS]

>[!TAB Padrão (Check-out Expresso)]

![check-out](assets/icon-check.png) do PayPal Check-out

Botão ![verificar](assets/icon-check.png) Cartão de crédito ou débito do PayPal

![verificar](assets/icon-check.png) configurações de check-out personalizado

![verificar](assets/icon-check.png) Preços padrão

![Verificação](assets/icon-check.png) **Disponível em mais de 200 países**

[![saiba mais](assets/learn-more-button.svg)](onboard.md)

>[!TAB Avançado (Totalmente suportado)]

![verificar](assets/icon-check.png) Cartão de débito

![verificar](assets/icon-check.png) crédito do PayPal

![verificar](assets/icon-check.png) campos de cartão de crédito

![botão Verificar](assets/icon-check.png) do Apple Pay

![botão Verificar](assets/icon-check.png) do Google Pay

![verificar](assets/icon-check.png) botões de Pagamento do PayPal

Botão ![verificar](assets/icon-check.png) Venmo

Botão ![verificar](assets/icon-check.png) Cartão de crédito ou débito do PayPal

Botão ![verificar](assets/icon-check.png) pagar mais tarde

![verificar](assets/icon-check.png) configurações de check-out personalizado

![verificar](assets/icon-check.png) Preços personalizados

![verificação](assets/icon-check.png) (recursos de preços N2/N3 - Somente EUA)

![check](assets/icon-check.png) Disponível em 37 países, incluindo Austrália, Áustria, Bélgica, Bulgária, Canadá, China, Chipre, República Tcheca, Dinamarca, Estônia, Finlândia, França, Alemanha, Grécia, Hong Kong, Hungria, Irlanda, Itália, Japão, Letônia, Liechtenstein, Lituânia, Luxemburgo, Malta, México, Países Baixos, Noruega, Polônia, Portugal, Romênia, Cingapura, Eslováquia, Eslovênia, Espanha, Suécia, Reino Unido, Estados Unidos. **Taxas negociadas disponíveis nos Estados Unidos (EUA), Canadá (CA), Austrália (AU), França (FR), Reino Unido (GB), Itália (IT), Países Baixos (NL), Alemanha (DE)**

[![saiba mais](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

Consulte as páginas da [política de ciclo de vida](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/release/planning/lifecycle-policy) e das [[!DNL Payment Services] notas de versão](release-notes.md) para obter mais informações sobre versões e lançamentos específicos.

Para obter as instruções completas e iniciar o processo de integração, consulte [Introdução ao [!DNL Payment Services]](onboard.md).

### Cartões de crédito e moedas aceitos

[!DNL Payment Services] aceita as moedas dos países em que está disponível. Consulte [Configuração de moeda](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/site-store/currency/currency-configuration) para obter mais informações sobre a configuração de taxas de moeda.

Para obter mais informações sobre as moedas e os métodos de pagamento disponíveis com os produtos e serviços do PayPal, consulte as seguintes páginas:

* [Documentação de moedas com suporte](https://developer.paypal.com/reports/reference/supported-currencies).

* [Documentação de métodos de pagamento](https://developer.paypal.com/payment-methods).
