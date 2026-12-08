---
title: Fluxo de integração do [!DNL Payment Services]
description: Conecte sua instância ao [!DNL Payment Services] concluindo a integração para sua implantação do Adobe Commerce, com etapas de sandbox e produção para PaaS, local e SaaS.
role: User
level: Intermediate
exl-id: 1ee8c660-0941-4378-a1d7-ae45de3de211
feature: Payments, Checkout, Integration, Paas, Saas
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
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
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
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '650'
ht-degree: 0%
---
# Fluxo de integração do [!DNL Payment Services]

Para começar a usar o [!DNL Payment Services], você deve concluir algumas etapas de integração. Para obter orientação, selecione a opção Adobe Commerce abaixo que melhor se alinha à instância e à versão da sua organização.

Este diagrama de fluxo mostra o processo geral de integração do [!DNL Payment Services] em todas as versões:

![Fluxo de integração](assets/flow-payment-services.png){width="700" zoomable="yes"}

Veja abaixo a sua versão específica do Adobe Commerce para integrar com o [!DNL Payment Services].

## Implementação do Hyvä

Se sua loja usar o Hyvä, conclua a instalação, integração e configuração do [!DNL Payment Services] antes de instalar o módulo de compatibilidade. Consulte [Temas Hyvä](hyva-themes.md) e [Check-out Hyvä](hyva-checkout.md) para obter os requisitos e as instruções de instalação.

## Identifique a instância e a versão

### Adobe Commerce ou Magento Open Source | v2.4.7+

Estes diagramas de fluxo mostram o processo geral de integração do [!DNL Payment Services] com um Adobe Commerce ou Magento Open Source mais recente do que a v2.4.7.

>[!BEGINTABS]

>[!TAB Sandbox]

Este diagrama de fluxo mostra o processo de integração da sandbox com uma Adobe Commerce ou Magento Open Source mais recente que a v2.4.7, em que [!DNL Payment Services] está incluído na Adobe Commerce.

![Fluxo de integração](assets/flow-sandbox-configuration-onboarding-2.4.7.png){width="700" zoomable="yes"}

**Etapas de integração para versões v2.4.7+ Parte 1: Sandbox**

1. [Conecte sua instância](connect.md#configure-commerce-services) aos Serviços Commerce. Essa conexão deve ser concluída apenas uma vez por instância do Commerce. [!BADGE Somente PaaS]{type=Informative tooltip="Aplicável a projetos do Adobe Commerce na nuvem somente (infraestrutura do PaaS gerenciada pela Adobe)."}
1. [Configurar o serviço de sandbox](sandbox.md#sandbox-onboarding)
1. Testar Pagamentos em um ambiente [sandbox](sandbox.md#test-in-sandbox-environment).

[![saiba mais](assets/learn-more-button.svg)](https://helpx.adobe.com/br/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Produção]

Este diagrama de fluxo mostra as etapas de produção necessárias para habilitar o [!DNL Payment Services].

![Fluxo de integração](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Etapas de integração para versões v2.4.7+ Parte 2: Produção**

1. Para começar a processar pagamentos de teste, [defina [!DNL Payment Services] como seu método de pagamento](production.md#set-payment-services-as-payment-method) no modo sandbox.
1. [Solicitar direitos de pagamentos](production.md#request-payments-entitlement-from-adobe) para habilitar a integração ao vivo.
1. [Conclua a integração do comerciante](production.md#complete-merchant-onboarding) para habilitar os pagamentos ao vivo para seus sites da Commerce.
1. [Obtenha sua [!DNL Payment Services] ID do Comerciante](production.md#configure-pricing-tier) e forneça-a ao setor de Vendas para configurar o tipo de preço correto.
1. [Habilite [!DNL Payment Services] no modo ativo](production.md#enable-live-payments) para iniciar o processamento de pagamentos ao vivo.
1. Testar Pagamentos nos ambientes [sandbox](sandbox.md#test-in-sandbox-environment) e [produção](production.md#test-in-production).

[![saiba mais](assets/learn-more-button.svg)](production.md)

>[!ENDTABS]

### Adobe Commerce ou Magento Open Source | v2.4.0-2.4.6 [!BADGE Somente PaaS]{type=Informative tooltip="Aplicável a projetos do Adobe Commerce na nuvem somente (infraestrutura do PaaS gerenciada pela Adobe)."}

Estes diagramas de fluxo mostram o processo geral de integração do [!DNL Payment Services] com o Adobe Commerce ou o Magento Open Source versões 2.4.0 a 2.4.6. Para começar a integração, baixe e instale o [!DNL Payment Services].

>[!BEGINTABS]

>[!TAB Sandbox]

Este diagrama de fluxo mostra as etapas da sandbox necessárias para a integração do [!DNL Payment Services] com o Adobe Commerce ou o Magento Open Source versões 2.4.0 a 2.4.6.

![Fluxo de integração](assets/flow-sandbox-installation-configuration-onboarding-2.4.0.png){width="700" zoomable="yes"}

**Etapas de integração para versões v2.4.0-2.4.6 Parte 1: Sandbox**

1. [Instale a [!DNL Payment Services] extensão](install.md#get-payment-services), se necessário.
1. [Obter credenciais de API](connect.md#obtain-api-credentials).
1. [Conecte sua instância](connect.md#configure-commerce-services) aos Serviços Commerce. Essa conexão deve ser concluída apenas uma vez por instância do Commerce.
1. [Configurar o serviço de sandbox](sandbox.md#sandbox-onboarding)
1. Testar Pagamentos em um ambiente [sandbox](sandbox.md#test-in-sandbox-environment).

[![saiba mais](assets/learn-more-button.svg)](https://helpx.adobe.com/br/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Produção]

Este diagrama de fluxo mostra o processo geral de habilitação do [!DNL Payment Services] em um ambiente de produção com o Adobe Commerce ou Magento Open Source versões 2.4.0 a 2.4.6.

![Fluxo de integração](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Etapas de integração para versões v2.4.0-2.4.6 Parte 2: Produção**

1. Para começar a processar pagamentos de teste, [defina [!DNL Payment Services] como seu método de pagamento](production.md#set-payment-services-as-payment-method) no modo sandbox.
1. [Solicitar direitos de pagamentos](production.md#request-payments-entitlement-from-adobe) para habilitar a integração ao vivo.
1. [Conclua a integração do comerciante](production.md#complete-merchant-onboarding) para habilitar os pagamentos ao vivo para seus sites da Commerce.
1. [Obtenha sua [!DNL Payment Services] ID do Comerciante](production.md#configure-pricing-tier) e forneça-a ao setor de Vendas para configurar o tipo de preço correto.
1. [Habilite [!DNL Payment Services] no modo ativo](production.md#enable-live-payments) para iniciar o processamento de pagamentos ao vivo.
1. Testar Pagamentos, nos ambientes [sandbox](sandbox.md#test-in-sandbox-environment) e [produção](production.md#test-in-production).

[![saiba mais](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

>[!NOTE]
>
>Se você não configurar os Serviços da Commerce no Administrador (Parte 1), não poderá configurar sandbox ou pagamentos em tempo real.

>[!MORELIKETHIS]
>
> * [Solução de problemas [!DNL Payment Services] instalação](https://experienceleague.adobe.com/pt-br/docs/experience-cloud-kcs/kbarticles/ka-26826)
> * [Conta de sandbox do PayPal não verificada](https://experienceleague.adobe.com/pt-br/docs/experience-cloud-kcs/kbarticles/ka-26836)
> * [Dados do relatório [!DNL Payment Services] atrasados](https://experienceleague.adobe.com/pt-br/docs/experience-cloud-kcs/kbarticles/ka-26837)
> * [Falha no cartão de crédito de teste com PayPal ao processar pagamentos em um ambiente de Sandbox](https://experienceleague.adobe.com/pt-br/docs/experience-cloud-kcs/kbarticles/ka-26825)
> * [Desabilitar a [!DNL Payment Services] extensão](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/configure-store/extensions#manage-extensions-1)