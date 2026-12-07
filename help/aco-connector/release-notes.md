---
title: Notas de versão do [!DNL Adobe Commerce Optimizer Connector]
description: Saiba mais sobre as notas de versão do [!DNL Adobe Commerce Optimizer Connector], incluindo novos recursos, correções de erros e problemas conhecidos para sincronização e exportação de catálogos.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/6NeLAfThvIWIyV4Y6OWtL8V9mC7lPy7UH-Zli8E-WEk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: f08fa0de-a550-4acd-b570-f81cf1d03aaf
    internal-label: Commerce ecosystem
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
subfeature_v2:
  - id: dad884f1-e840-49a1-970e-2f965bdbc410
    internal-label: Extensions
  - id: a40ebd6b-b542-4432-a730-1803ef74518d
    internal-label: Data Transfer
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: d5196ad9e89d07f203b04e5a376c57ba7b18ce77
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 0%
---
# Notas de versão do Adobe Commerce Optimizer Connector

Essas notas de versão descrevem todas as versões do [!DNL Adobe Commerce Optimizer Connector] e incluem:

![Novos](../assets/new.svg) Novos recursos
![Correção de um problema](../assets/fix.svg) Correções e melhorias
![Problema conhecido](../assets/bug.svg) Problemas conhecidos

## Versões de 2026

### Versão 1.2.2

_4 de dezembro de 2026_

![Correção](../assets/fix.svg) **Aprimoramento da validação de URL para solicitações de API.** Essa correção reduz o risco de as credenciais serem expostas a destinos não intencionais. <!--MDEE-1495-->

### Versão 1.2.1

_19 de outubro de 2026_

![Correção](../assets/fix.svg) **Comportamento de sincronização de categoria preservada**-O Conector Adobe Commerce Optimizer retém o caminho da URL e o código de exibição de repositório como identificadores de feed de categoria, mantendo a sincronização correta. Quando as categorias são movidas em uma árvore de categorias, novos caminhos são sincronizados e os caminhos anteriores são removidos.<!--MDEE-1473-->

### Versão 1.2.0

_13 de outubro de 2026_

![Correção](../assets/fix.svg) Habilite o feed de lojas para o serviço de Pagamento. <!--MDEE-1459-->
![Correção](../assets/fix.svg) Os vídeos de produtos agora são sincronizados com [!DNL Adobe Commerce Optimizer], preservando sua ordem de classificação configurada. <!--DATA-7320-->

### Versão 1.1.1

_30 de setembro de 2026_

![Correção](../assets/fix.svg) A ordem da imagem do produto é preservada nas experiências de comércio. O [!DNL Adobe Commerce Optimizer Connector] agora sincroniza a ordem de classificação de cada imagem do produto com o Adobe Commerce Optimizer, portanto, as imagens do produto são exibidas na sequência desejada.<!--MDEE-1468-->

### Versão 1.1.0

_2 de setembro de 2026_

![Novos](../assets/new.svg) **Atributos de categoria agora incluídos na sincronização de catálogo** - O [!DNL Adobe Commerce Optimizer Connector] agora sincroniza atributos de categoria e seus metadados para [!DNL Adobe Commerce Optimizer], portanto, atributos de categoria personalizados estão disponíveis para merchandising. <!--MDEE-1373-->

### Versão 1.0.17

_1º de setembro de 2026_

![Correção](../assets/fix.svg) **Sincronização mais rápida de catálogo para lojas com várias exibições de loja**-O [!DNL Adobe Commerce Optimizer Connector] agora filtra produtos e categorias por exibição de loja antes de extrair dados de feed, em vez de extrair cada exibição de loja e descartar os resultados irrelevantes posteriormente. Essa atualização reduz significativamente o tempo de sincronização e ressincronização de catálogos com muitas exibições de loja. <!--MDEE-1441-->

### Versão 1.0.16

_7 de agosto de 2026_

![Correção](../assets/fix.svg) **A sincronização do catálogo não é mais paralisada na configuração inválida**-Correção de um problema em que a sincronização do catálogo poderia ser executada indefinidamente se a configuração [!DNL Adobe Commerce Optimizer Connector] estivesse ausente ou fosse inválida. A sincronização agora é concluída e registra um aviso em vez de continuar a ser executada. <!--MDEE-1413-->

![Correção](../assets/fix.svg) **Solicitações de administrador [!DNL Adobe Commerce Optimizer] mais confiáveis**-Correção de um problema em que [!DNL Adobe Commerce Optimizer Connector] poderia usar uma URL incorreta para [!DNL Adobe Commerce Optimizer] solicitações de administrador, o que poderia causar falha nessas solicitações. <!--COMOPT-2288-->

![Correção](../assets/fix.svg) **Operações mais confiáveis de atualização e correção**-Correção de um problema em que as operações de atualização e correção podiam ter como alvo o ambiente errado, o que poderia causar falha nas solicitações. <!--COMOPT-2288-->

### Versão 1.0.15

_10 de julho de 2026_

![Correção](../assets/fix.svg) Adicionado suporte à classificação ao feed de Categorias. <!--MDEE-1409-->

### Versão 1.0.14

_11 de junho de 2026_

![Correção](../assets/fix.svg) **Compatibilidade com o PHP 8.5** - O [!DNL Adobe Commerce Optimizer Connector] agora oferece suporte ao PHP 8.5, para que você possa atualizar o ambiente [!DNL Adobe Commerce] sem interromper a funcionalidade do conector ou a sincronização do catálogo. <!--MDEE-1388-->

![Correção](../assets/fix.svg) **Atualização de catálogos de preços após alterações de moeda** - Os preços atualizados são refletidos automaticamente no Adobe Commerce Optimizer após alterações de moeda. <!--MDEE-1384-->

![Correção](../assets/fix.svg) **A navegação respeita categorias pai desabilitadas ou ocultas** - Os produtos de hierarquias de categorias desabilitadas ou ocultas não aparecem mais inesperadamente em experiências de navegação.<!--MDEE-1385-->

![Correção](../assets/fix.svg) **URLs de categoria consistentes após atualizações de preparo** - Os links de categoria e a navegação permanecem precisos após a aplicação das atualizações de preparo. <!--MDEE-1395-->

### Versão 1.0.13

_6 de maio de 2026_

![Correção](../assets/fix.svg) **Melhoria das [!DNL Adobe Commerce Optimizer Connector] instruções de configuração** - Atualização da página de configuração [!DNL Adobe Commerce Optimizer] no Administrador do Commerce para vincular ao _[!DNL Adobe Commerce Optimizer Connector]Guia de Integração_.
<!--COMOPT-1922-->

![Correção](../assets/fix.svg) **[!DNL Adobe Commerce Optimizer Connector]aprimoramento de metadados** - O [!DNL Adobe Commerce Optimizer Connector] agora inclui sua versão instalada no cabeçalho de metadados. Essa melhoria permite que as equipes identifiquem rapidamente qual versão do conector está em uso durante a solução de problemas ou os compromissos de suporte.<!--MDEE-1323-->

### Versão 1.0.12

_2 de abril de 2026_

![Novo](../assets/new.svg) **Adição de suporte ao feed de Categorias no comando `saas:resync`**-Agora é possível atualizar e exibir facilmente os dados de categoria mais recentes usando o comando da CLI `saas:resync`:

```shell
bin/magento saas:resync --feed=categories
```

### Versão 1.0.11

_10 de março de 2026_

![Correção de um problema](../assets/fix.svg) que bloqueava o acesso à página de configuração [!DNL Commerce Services Connector] dos menus do Administrador do Commerce **[!UICONTROL System]** e **[!UICONTROL Configuration]** quando o [!DNL Adobe Commerce Optimizer Connector] estava instalado em uma instância [!DNL Adobe Commerce].  Agora, você pode acessar a página de configuração [!DNL Commerce Services Connector] quando ambas as extensões estiverem instaladas. <!--MDEE-1322-->


### Versão 1.0.10

_9 de março de 2026_

![Correção](../assets/fix.svg) Se você acessar a página **[!UICONTROL Data Feed Sync Status]** antes de concluir a configuração do conector, agora você será redirecionado automaticamente para a página de configuração do conector. Esse fluxo guiado garante que a instalação do conector seja concluída e ajuda a evitar erros causados pela falta de configurações que poderiam resultar em itens de status com falha ou incompletos.<!--MDEE-1296-->

### Versão v1.0.9

_1º de março de 2026_

Versão de disponibilidade geral do [!DNL Adobe Commerce Optimizer Connector].

>[!NOTE]
>
>Se você participou do programa Beta para o [!DNL Adobe Commerce Optimizer Connector] e tem uma versão anterior da extensão instalada, atualize para a versão de disponibilidade geral para receber as atualizações mais recentes.
