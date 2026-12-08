---
title: Configurar o teste de sandbox
description: Use uma conta de sandbox do PayPal e a integração do administrador para executar o [!DNL Payment Services] no modo de teste antes dos pagamentos ao vivo (Adobe Commerce na nuvem, no local e SaaS).
role: Admin, User
level: Intermediate
exl-id: 99c14b4e-e6cf-48f9-9546-5c0d5c71464d
feature: Payments, Checkout, Configuration, Install, Paas, Saas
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
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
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
source-wordcount: '774'
ht-degree: 0%
---
# Configurar o teste de sandbox

Antes de iniciar a integração da sandbox, você deve se inscrever para obter uma conta gratuita do desenvolvedor do PayPal e criar contas de comerciante (para usar na integração) e de comprador (para usar para testar o check-out). Você pode criar várias contas de desenvolvedor, se desejar.

Uma conta de sandbox do PayPal permite usar [!DNL Payment Services] no modo de teste. O PayPal exige que você use uma conta de teste, email e senha de sandbox de negócios gerada pelo Portal do desenvolvedor do PayPal para integração com a sandbox. *Não crie outra conta durante o processo de integração da sandbox.*

## Integração com sandbox

Para concluir a integração da sandbox:

1. Navegue até a [página Conta de Desenvolvedor do PayPal](https://developer.paypal.com/developer/accounts/).
1. Clique em **[!UICONTROL Log in to Dashboard]** e faça logon com sua conta de teste de sandbox Comercial gerada pelo Portal do Desenvolvedor do PayPal ou clique em **Inscrever-se** para criar uma conta.
1. Criar uma conta de sandbox do PayPal:
   1. Vá para _[!UICONTROL Testing Tools]_>**[!UICONTROL Sandbox Accounts]**.
   1. Clique em **[!UICONTROL Create account]**.

      Se você criou uma conta de sandbox do PayPal durante o processo de integração do PayPal com sandbox, deverá [redefinir sua sandbox de integração](#reset-your-sandbox-account), pois, ou não poderá verificar seu email.

   1. Select **[!UICONTROL Business]** como o Tipo de Conta e clique em **[!UICONTROL Create]**.
   1. Na seção _[!UICONTROL Sandbox Accounts]_, clique nos três pontos na coluna&#x200B;_[!UICONTROL Manage accounts]_ para a conta de sandbox que você criou.
   1. Clique em **[!UICONTROL View/edit account]**.

      ![PayPal - Exibir/editar conta de sandbox](assets/onboarding-viewedit-sandbox.png){width="300" zoomable="yes"}

   1. Copie e salve a ID de email e a senha gerada pelo sistema para uso futuro.

1. Na barra lateral _Admin_, vá para **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.
1. Clique em **[!UICONTROL Sandbox onboarding]**.

   Essa opção estará visível se você ainda não tiver concluído a integração da sandbox para [!DNL Payment Services].

   Uma ID de comerciante de sandbox é gerada automaticamente e preenchida em [configurações](configure-admin.md). Não altere ou altere esta ID.

   Você tem uma janela do PayPal para conectar uma conta do PayPal para começar a aceitar pagamentos.

1. Digite o email e a senha da conta de sandbox do PayPal gerada na etapa 3 (não as informações da conta comercial do PayPal) e seu país ou região.
1. Clique em **[!UICONTROL Next]**.

   ![PayPal - Conectar conta do PayPal para pagamentos](assets/paypal-connectacct.png){width="300" zoomable="yes"}

1. Continue a seguir o fluxo do PayPal, usando suas credenciais de conta de sandbox salvas anteriormente.
1. Na barra lateral _Admin_, vá para **[!UICONTROL Sales]** > **[!UICONTROL Payment Services]**.

   O botão **[!UICONTROL Sandbox onboarding]** não está mais visível e você vê o texto &quot;Pagamentos de sandbox pendentes&quot;.

   Quando a integração da sandbox do PayPal for aprovada, você deverá ver uma notificação informando que o sistema de pagamento está no modo de sandbox e não está processando pagamentos em tempo real.

>[!IMPORTANT]
>
>Se você revogar o consentimento de [!DNL Payment Services] para [!DNL Adobe Commerce] e [!DNL Magento Open Source] para o processamento de seus pagamentos (nas configurações de sua conta do PayPal), os pedidos em seu armazenamento não poderão ser processados por [!DNL Payment Services]. Na página inicial dos Serviços de pagamento, é exibido um alerta sobre o consentimento revogado. Para ignorar o alerta, clique em **[!UICONTROL Do not show again]**.

### Redefinir sua conta de sandbox

Se você criou uma conta de sandbox do PayPal durante o processo de integração do PayPal com sandbox, é necessário redefinir sua sandbox de integração porque não é possível verificar seu email.

Para redefinir sua conta de sandbox:

1. Clique em **[!UICONTROL Reset sandbox]**. [Criar uma conta de sandbox comercial do PayPal](https://developer.paypal.com/sandbox-testing/accounts#create-a-sandbox-account).
1. Clique em **[!UICONTROL Sandbox onboarding]** e conclua o próximo conjunto de etapas.

## Habilitar número de telefone de contato

O número de telefone de contato permite obter os números de telefone de contato que o PayPal coleta de seus clientes. O PayPal sempre coleta números de telefone de contato dos titulares de contas do PayPal para ajudar a confirmar suas identidades e contatá-los para resolver problemas em suas contas ou para concluir seus processos de atendimento. No entanto, o PayPal desencoraja o uso de números de telefone de contato diretamente do comerciante, pois pode afetar negativamente as vendas. Consulte a documentação do [PayPal obter números de telefone de contato](https://www.sandbox.paypal.com/unifiedsettings/webPreferences) para obter mais informações.

Este recurso é `off` por padrão. Ao ativá-lo, os administradores de loja podem ver números de telefone quando um cliente conclui um fluxo de Check-out de marca fora da página de check-out.

>[!IMPORTANT]
>
>Essa configuração não se aplica a outros fluxos de check-out.

## País do comprador

Na produção, o PayPal usa a geolocalização do comprador para determinar quais métodos de pagamento estão disponíveis nos fluxos de finalização e expresso. Como o modo de sandbox não oferece suporte à geolocalização, use a configuração **País do comprador** para simular a localização do comprador e controlar quais métodos de pagamento são renderizados.

Esta configuração é útil para testar métodos de pagamento específicos da região, como Venmo (somente EUA), Pagar Mais Tarde (EUA e Reino Unido) ou [Métodos de Pagamento Locais](payments-options.md#local-payment-methods) (Europa), sem precisar de uma VPN.

Para configurar o país do Comprador:

1. Na barra lateral _Admin_, navegue até **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. No painel esquerdo, expanda **[!UICONTROL Sales]** e selecione **[!UICONTROL Payment Methods]**.

1. Expanda a seção _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. Na seção _[!UICONTROL Payment Services]_, expanda a seção&#x200B;_[!UICONTROL General Configuration]_.

1. Defina **[!UICONTROL Method]** como `Sandbox`.

1. Select o país desejado na lista suspensa **[!UICONTROL Buyer's country]**.

1. Clique em **[!UICONTROL Save Config]** para salvar suas alterações.

   >[!NOTE]
   >
   >A configuração **[!UICONTROL Buyer's country]** aparece somente quando o método está definido como `Sandbox`. Isso não afeta os ambientes de produção.

## Teste em ambiente de sandbox

É altamente recomendável usar testes de espaços de dados para ambientes de integração e preparo, e testar Pagamentos em produção, com cartões de crédito e bancos reais, antes de expor essa funcionalidade para os compradores.

Consulte [Testar e validar](test-validate.md) para obter mais informações.
