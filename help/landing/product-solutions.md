---
title: Soluções de produtos da Commerce
description: Saiba como usar selos para identificar a documentação que se aplica a diferentes soluções da Adobe Commerce (SaaS, PaaS, local).
feature: Paas, Saas
recommendations: noDisplay, noCatalog
hide: true
exl-id: 5ba1fa65-391f-4af7-8c40-d8314ec9d3e5
TQID: 'https://experienceleague.adobe.com/oZhTlFfL9a27vwbBhbSVS2NYptl13DDkYJZcuV0cM5U'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0361b1e5a37dc34cedd49d78c3efe196d6b0d3ca
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 0%
---
# Soluções de produtos da Adobe Commerce

A Adobe oferece várias soluções para atender aos requisitos de seu negócio de comércio eletrônico. A documentação do Adobe Commerce no site [Experience League](https://experienceleague.adobe.com/pt-br/docs/commerce) e [Adobe Developer](https://developer.adobe.com/commerce/docs/) fornece aos clientes recursos de autoatendimento que oferecem suporte a todas as soluções. No entanto, navegar por um volume tão grande de conteúdo pode ser desafiador sem orientação.

>[!NOTE]
>
>Para obter mais informações sobre os recursos disponíveis no [!DNL Adobe Commerce as a Cloud Service] (SaaS) e como esses recursos estão alinhados com outras versões do Adobe Commerce, como o [!DNL Adobe Commerce on Cloud] e o [!DNL Adobe Commerce on Premises] (PaaS), consulte a [Comparação de recursos](../cloud-service/feature-comparison.md).

## Medalhas

As medalhas ajudam a identificar rapidamente a relevância da documentação da Commerce para a solução de produto específica. Esse sistema de selos é especialmente útil quando o conteúdo se aplica a apenas uma solução.

Se um selo for exibido, significa que o conteúdo se aplica somente à solução especificada. Se nenhum emblema for exibido, significa que o conteúdo se aplica a todas as soluções da Adobe Commerce.

Por exemplo, se estiver usando o Adobe Commerce as a Cloud Service, você deve ignorar o conteúdo sobre a [instalação](../product-recommendations/install-configure.md#install-product-recommendations) da extensão Product Recommendations e a [configuração](../product-recommendations/install-configure.md#configure-product-recommendations) do Commerce Services Connector. O Adobe conclui essas etapas automaticamente ao criar uma instância.

### Definições

A tabela a seguir define os emblemas que são exibidos na documentação do Adobe Commerce:

>[!BEGINSHADEBOX]

![info](../cloud-service/assets/Smock_InfoOutline_18_N.svg) Os emblemas descritos aqui se aplicam especificamente à documentação do Adobe Commerce. Eles não representam como as medalhas são usadas na documentação de outros produtos da Adobe Experience Cloud.

>[!ENDSHADEBOX]

#### [!BADGE Somente SaaS]{type=Positive tooltip="Aplicável somente a projetos do Adobe Commerce as a Cloud Service e do Adobe Commerce Optimizer (infraestrutura SaaS gerenciada pela Adobe)."}

Esta medalha identifica somente a documentação dos projetos do [Adobe Commerce as a Cloud Service](../cloud-service/overview.md) e do [Adobe Commerce Optimizer](../optimizer/overview.md). Esses projetos são executados em uma plataforma SaaS totalmente gerenciada, com o Adobe lidando com atualizações, segurança e escalabilidade para que os clientes possam se concentrar em seus negócios.

#### [!BADGE Somente PaaS]{type=Informative tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."}

Este selo identifica a documentação relacionada ao [Adobe Commerce na nuvem](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/overview) e somente projetos locais. Os projetos do Adobe Commerce na nuvem são hospedados em uma solução de plataforma como serviço (PaaS) totalmente gerenciada e nativa em nuvem com todos os recursos principais da Adobe Commerce em um ambiente pré-provisionado. Os projetos locais são hospedados em infraestrutura gerenciada pelo cliente.

>[!NOTE]
>
>A menos que indicado de outra forma, essa definição também inclui projetos auto-hospedados com base no código de base do Magento Open Source.

#### [!BADGE Roteiro]{type=Neutral tooltip="Em breve"}

Este selo identifica a documentação dos recursos que estão planejados para uma versão futura. Esses recursos estão atualmente em estágios de desenvolvimento ou planejamento e ainda não estão disponíveis para uso geral. O selo de roteiro ajuda os clientes a entender quais recursos estão por vir e planejar de acordo com implementações futuras.

### Regras

Use essas regras para entender qual conteúdo se aplica a cada solução da Adobe Commerce:

- **Selos de nível de página**: esses selos são exibidos na parte superior de uma página (acima do título da página). Eles indicam que _todos_ o conteúdo da página se aplica somente à solução especificada.

- **Selos de nível de seção**: esses selos são exibidos imediatamente abaixo de todos os outros títulos em uma página (exceto o título da página). Eles indicam que o conteúdo dessa seção se aplica somente à solução especificada.

- **Medalhas embutidas**: essas medalhas são exibidas em todos os elementos de página que não sejam de cabeçalho, como tabelas, parágrafos e listas. Eles indicam que o conteúdo desse elemento se aplica somente à solução especificada.

>[!NOTE]
>
>Os emblemas são destinados a serem mutuamente exclusivos. Isso significa que você não verá mais de um selo de nível de página ou seção na mesma página ou seção. No entanto, vários emblemas em linha na mesma página ou na mesma seção são possíveis.
