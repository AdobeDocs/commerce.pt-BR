---
title: Como funciona a integração com Commerce de terceiros
description: Saiba como um catálogo de comércio de terceiros se conecta a [!DNL Adobe Brand Visibility] por meio de [!DNL Adobe Commerce Optimizer], desde a assimilação até a sincronização.
role: Admin, User, Developer
recommendations: noCatalog
source-git-commit: 0eda6a850438207767f280787a4295806f946405
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 1%
---
# Como funciona a integração de comércio de terceiros

Os comerciantes em plataformas como [!DNL Salesforce B2C Commerce], [!DNL SAP Commerce] ou uma plataforma interna podem usar [!DNL Adobe Brand Visibility] sem replataforma. Você mantém sua plataforma de comércio, loja e sistema de catálogo e envia seu catálogo de produtos para o [!DNL Adobe Commerce Optimizer]. [!DNL Adobe Brand Visibility] usa esse catálogo para gerar o [PDP e o enriquecimento do catálogo](../../enrich-products/overview.md) para que você o analise e aprove.

>[!NOTE]
>
>Este recurso está disponível com o [!DNL Adobe Commerce Optimizer] e o [!DNL Adobe Commerce Optimizer] headless. Este guia usa [!DNL Adobe Commerce Optimizer] para fazer referência a ambos.

## Como os dados fluem {#data-flow}

A imagem a seguir mostra como um catálogo de comércio de terceiros é enviado para [!DNL Adobe Brand Visibility] por meio de [!DNL Adobe Commerce Optimizer].

![Visão geral da integração de terceiros](../../assets/abv-integration-overview.png)

| Direção | O que se move |
| --- | --- |
| **Catálogo externo para[!DNL Adobe Brand Visibility]** | Seu catálogo conectado fornece dados de produto e URL que [!DNL Adobe Brand Visibility] usa para gerar oportunidades e sugestões. |
| **[!DNL Adobe Brand Visibility]para catálogo e vitrine** | O enriquecimento do catálogo aprovado é gravado conforme descrito em [Fontes de catálogo com suporte](../../overview.md#supported-catalog-sources). O enriquecimento aprovado do PDP é entregue aos agentes de IA na loja por meio da opção Otimizar na Edge. |

O vídeo a seguir demonstra a integração entre o Adobe Brand Visibility e o Adobe Commerce Optimizer usando uma loja Salesforce Commerce Cloud.

>[!VIDEO](https://video.tv.adobe.com/v/3509187?captions=por_br)

## Benefícios {#benefits}

- **Nenhuma replataforma.** O [!DNL Adobe Commerce Optimizer] funciona com a plataforma, a loja e o sistema de catálogos existentes.
- **Um feed para ambas as otimizações.** Um único feed de catálogo para [!DNL Adobe Commerce Optimizer] habilita o enriquecimento de PDP e o enriquecimento de catálogo.
- **Enriquecer uma vez, usar em qualquer lugar.** Depois de sincronizar o enriquecimento do catálogo novamente, ele chega à sua loja, marketplaces, feeds de publicidade e outros canais que usam seu catálogo.
- **Nenhuma alteração de vitrine para enriquecimento de PDP.** Ele é disponibilizado somente para agentes de IA na borda da CDN, de modo que você não altera o código ou os modelos da loja.
- **Você permanece no controle.** Revise e aprove cada sugestão antes que ela entre em vigor e reverta a qualquer momento. O Adobe nunca escreve diretamente na sua plataforma de comércio.

## Arquitetura {#architecture}

![Arquitetura de comércio de terceiros](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **Enviar seu catálogo para [!DNL Adobe Commerce Optimizer].** Uma integração executada no [!DNL Adobe App Builder] lê os dados do produto da sua plataforma e os envia para o [!DNL Adobe Commerce Optimizer].
1. **Revisar sugestões em [!DNL Adobe Brand Visibility].** O [!DNL Adobe Brand Visibility] analisa o catálogo e as páginas de produtos e gera sugestões de enriquecimento de catálogo e PDP. Você os revisa, edita e aprova.
1. **Implantar otimizações aprovadas.**
   - **Enriquecimento de PDP (3a):** O [!DNL Adobe Brand Visibility] implanta otimizações de PDP aprovadas na borda da CDN por meio da opção Otimizar no Edge. Os agentes de IA recebem a página enriquecida. Os compradores recebem sua página original.
   - **Enriquecimento de catálogo (3b):** [!DNL Adobe Brand Visibility] grava otimizações de catálogo aprovadas em [!DNL Adobe Commerce Optimizer] como uma camada. Seu catálogo base em [!DNL Adobe Commerce Optimizer] não foi alterado.
1. **Recuar o catálogo otimizado.** [!DNL Adobe Commerce Optimizer] emite um evento quando um produto é otimizado. Uma segunda integração do App Builder acompanha o evento, lê o produto otimizado e o grava na fonte da verdade do catálogo.

### O que muda e onde {#what-changes}

| | Enriquecimento de PDP | Enriquecimento do catálogo |
| --- | --- | --- |
| O que muda | Uma versão voltada para IA da página do produto com dados estruturados do produto | Nome e descrição do produto |
| Onde mora a mudança | Na borda da CDN | No [!DNL Adobe Commerce Optimizer] como a camada [!DNL Adobe Brand Visibility], em seguida, no catálogo depois de sincronizá-lo novamente |
| Quem vê | Somente agentes de IA | Todos, em todos os canais que usam seu catálogo |
| Alterações no back-end do catálogo ou comércio | Nenhum | Somente o que a sua integração de sync-back grava |
| Trabalho do desenvolvedor | Assimilação do catálogo | Assimilação de catálogo e integração sync-back |
| Reversão | Reverter em [!DNL Adobe Brand Visibility]. A borda do para de fornecer a otimização. | Reverter em [!DNL Adobe Brand Visibility]. O [!DNL Adobe Commerce Optimizer] remove a camada, e sua integração de retorno de sincronização restaura os valores originais. |

## Principais conceitos {#key-concepts}

| Termo | Definição |
| --- | --- |
| Catalogar fonte da verdade | O sistema em que os dados do produto são gerenciados hoje, como a plataforma de comércio ou o sistema de gerenciamento de informações do produto (PIM). |
| Catálogo base | Os dados inalterados do produto enviados para [!DNL Adobe Commerce Optimizer]. |
| Origem do catálogo | Um conjunto de dados de produto específico da localidade em [!DNL Adobe Commerce Optimizer], como `en-US`. Você envia cada produto uma vez por origem de catálogo. |
| Camada de catálogo | Um conjunto de substituições armazenadas sobre o catálogo base sem alterá-lo. [!DNL Adobe Brand Visibility] grava o enriquecimento do catálogo em uma camada denominada [!DNL Adobe Brand Visibility]. |
| Exibição de catálogo | Uma exibição configurada do catálogo [!DNL Adobe Commerce Optimizer] que define a origem e as camadas do catálogo que são retornadas. A leitura de um produto por meio de uma visualização de catálogo retorna o catálogo base com camadas mescladas no. |

## Tecnologias Adobe {#adobe-technologies}

| Tecnologia | Função nesta solução |
| --- | --- |
| [!DNL Adobe Brand Visibility] | Fornece insights de visibilidade de IA. Gera, implanta e reverte otimizações de PDP e catálogo. |
| [!DNL Adobe Commerce Optimizer] | Serviço de catálogo e merchandising de software como um serviço (SaaS). Armazena seu catálogo base e a camada [!DNL Adobe Brand Visibility], e fornece a página [!UICONTROL Data Sync], as exibições de catálogo e os eventos de catálogo. |
| [!DNL Commerce Cloud Manager] | Fornece sua ID de locatário, região e tipo de ambiente do [!DNL Adobe Commerce Optimizer]. |
| API e SDKs de assimilação de dados do [!DNL Adobe Commerce Optimizer] | API REST e SDKs TypeScript/JavaScript e Java para enviar produtos, metadados de atributo, categorias, tabelas de preços e preços. |
| API do GraphQL de merchandising [!DNL Adobe Commerce Optimizer] | Lê o produto otimizado em uma exibição de catálogo. |
| [!DNL Adobe Developer Console] | Cria o projeto, as credenciais, os serviços de API e os registros de evento para suas integrações. |
| [!DNL Adobe App Builder] e [!DNL Adobe I/O Runtime] | Hospede as integrações de assimilação e de retorno de sincronização como ações em tempo de execução, com agendamento e armazenamento de estado do aplicativo. |
| [!DNL Adobe I/O Events] | Entrega [!DNL Adobe Commerce Optimizer] eventos de catálogo à sua ação de Tempo de Execução de sincronização. |

## Pré-requisitos {#prerequisites}

Além dos [pré-requisitos gerais](../../prerequisites.md), você precisa:

| O que você precisa | Por que | Onde obter |
| --- | --- | --- |
| [!DNL Adobe Commerce Optimizer] locatário (começa com uma sandbox) | Armazena seu catálogo e o catálogo otimizado. | [!DNL Commerce Cloud Manager]. Observe a ID do locatário, a região (como `na1`) e o tipo de ambiente. |
| Projeto [!DNL Adobe Developer Console] na mesma organização da Adobe, criado a partir do modelo [!DNL Adobe App Builder] | Hospeda os aplicativos de assimilação e de sincronização. | [!DNL Adobe Developer Console] |
| Serviços de API: [!DNL Adobe Commerce Optimizer Ingestion], [!DNL I/O Events] e [!DNL I/O Management API] | Permitir que seus aplicativos enviem dados para [!DNL Adobe Commerce Optimizer] e assinem seus eventos. | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## Ciclo de vida da implementação {#implementation-lifecycle}

![Ciclo de vida da implementação](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| Etapa | O que você configurou | Proprietário | Concluído quando |
| --- | --- | --- | --- |
| Antes de começar: [Prepare seus dados de catálogo](prepare-catalog-data.md) | Um mapeamento de campos entre sua plataforma e o [!DNL Adobe Commerce Optimizer] | Desenvolvedor e merchandiser | O mapeamento abrange dados principais, de intenção e de relacionamento. |
| [Etapa 1: Assimilar o catálogo](ingest-catalog.md) | Um aplicativo de assimilação e uma visualização de catálogo | Desenvolvedor | Os produtos aparecem na página [!UICONTROL Data Sync] e podem ser lidos na exibição do catálogo. |
| [Etapa 2: sincronizar dados enriquecidos novamente](sync-back.md) | Um aplicativo de sync-back que grava nomes enriquecidos e descrições na sua plataforma | Desenvolvedor | O aplicativo está implantado e inscrito em [!DNL Adobe Commerce Optimizer] eventos de catálogo. |
| [Etapa 3: Conectar [!DNL Adobe Commerce Optimizer]](../optimizer.md) | A conexão entre [!DNL Adobe Brand Visibility] e seu locatário | [!DNL Adobe Brand Visibility] administrador | [!DNL Adobe Brand Visibility] mostra a conexão como ativa. |

Após concluir essas etapas, o [!DNL Adobe Brand Visibility] lê seu catálogo do [!DNL Adobe Commerce Optimizer] e o enriquecimento aprovado do catálogo volta automaticamente para a fonte da verdade do catálogo.
