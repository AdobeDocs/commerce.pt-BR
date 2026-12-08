---
title: Instalar ou Atualizar [!DNL Live Search]
description: Saiba mais sobre os requisitos e as etapas do sistema para instalar ou atualizar o [!DNL Live Search] no Adobe Commerce.
autotag-review: '2026-06-17T15:08:59.000Z'
role: Admin, Developer
exl-id: 45b985f1-9afb-4a07-93e8-f2fe231c5400
badgePaas: label="Somente PaaS" type="Informative" url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."
TQID: https://experienceleague.adobe.com/63Lia0NKyJV2ngoXLlcGkciK3xZWYsmtwzfkyOg5Bfw
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
last-update: 2026-09-16
source-git-commit: 70a28237d3c5b35e70f47002b7c1f3066f9c125d
workflow-type: tm+mt
source-wordcount: '2987'
ht-degree: 0%
---
# Instalar ou atualizar [!DNL Live Search]

O Adobe Commerce [!DNL Live Search] e o [[!DNL Catalog Service]](../catalog-service/guide-overview.md) trabalham juntos para fornecer uma solução de pesquisa intuitiva, relevante e eficiente. Essa solução permite que seus clientes encontrem exatamente o que precisam, rapidamente. Especificamente, [!DNL Catalog Service] exibe seus dados de catálogo para serviços SaaS, como [!DNL Live Search] para usar.

Este artigo fornece as instruções passo a passo para implementar o [!DNL Live Search] com o [!DNL Catalog Service]. Para atualizar uma instalação existente, consulte [Atualizando o Live Search](#updating-live-search).

## Público-alvo

Este artigo destina-se ao desenvolvedor ou ao integrador de sistemas de sua equipe responsável pela instalação e configuração da instância do Adobe Commerce.

## Requisitos

- [Adobe Commerce](https://business.adobe.com/br/products/magento/magento-commerce.html) 2.4.4+. Para obter detalhes, consulte [Requisitos do sistema](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/installation-guide/system-requirements){target="_blank"}.
- Execução de trabalhos e indexadores do cron

>[!IMPORTANT]
>
>Antes de implementar o [!DNL Live Search], consulte a seção [Limites e Limites](boundaries-limits.md) para garantir que o [!DNL Live Search] atenda às suas necessidades comerciais.

## Atualizações importantes

- A partir do [!DNL Live Search] 3.0.2, a extensão [!DNL Catalog Service] é agrupada com a instalação.

- Desde [!DNL Live Search] 4.0.0, o adaptador de pesquisa foi [descontinuado](release-notes.md#live-search-400).

## Plataformas compatíveis

- Adobe Commerce na nuvem (ECE): 2.4.4+
- Adobe Commerce no local (EE) : 2.4.4+

>[!IMPORTANT]
>
> **Disponibilidade para HIPAA**
>
>Se você estiver usando o Adobe Commerce com a extensão pronta para HIPAA e o complemento de assistência médica, não processe nenhuma informação de saúde protegida (PHI) por meio do Live Search. O Live Search não é um serviço pronto para HIPAA.
>
>Para obter detalhes, consulte [Disponibilidade do HIPAA no Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/start/compliance/hipaa-ready-service/overview) e a orientação [Operações](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/start/compliance/hipaa-ready-service/operations), que lista o Live Search entre os serviços do Commerce que não são prontos para HIPAA.

## Visão geral do fluxo de trabalho

A integração do [!DNL Live Search] exige que você:

1. [Instalar](#install) a extensão [!DNL Live Search]
1. [Configurar](#configure) as chaves de API
1. [Sincronizar](#sync) seus dados de catálogo
1. [Verificar](#verify) se os dados do catálogo foram exportados
1. [Configurar](#configuredata) os dados
1. [Testar](#test) a conexão
1. [Validar](#capture) se os eventos estão capturando dados
1. [Personalizar](#customize) sua loja

## &#x200B;1. Instalar a extensão [!DNL Live Search] {#install}

[!DNL Live Search] está instalado como uma extensão do [Adobe Marketplace](https://commercemarketplace.adobe.com/magento-live-search.html) até o [Composer](https://getcomposer.org/). Após instalar e configurar o [!DNL Live Search], o Adobe [!DNL Commerce] começa a compartilhar dados de pesquisa e catálogo com serviços SaaS. Neste ponto, os usuários do *Administrador* podem configurar, personalizar e gerenciar aspectos de pesquisa, sinônimos e regras de merchandising.

>[!BEGINTABS]

>[!TAB Nova instância do Commerce]

Siga estas instruções se estiver instalando o [!DNL Live Search] em uma nova instância do Commerce.

1. Confirme se os [trabalhos do cron](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) e os [indexadores](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/tools/index-management) estão em execução.

1. Use o Composer para adicionar o módulo Live Search ao seu projeto:

   ```bash
   composer require magento/live-search --no-update
   ```

1. Atualize as dependências e instale a extensão:

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. Desabilite o [!DNL OpenSearch] e os módulos relacionados e instale o [!DNL Live Search]. [!DNL OpenSearch] e [!DNL Live Search] não podem ser habilitados na mesma instância do Commerce.

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch8 Magento_Elasticsearch7 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   O [!DNL Elasticsearch] continua gerenciando solicitações de pesquisa da loja enquanto o serviço do [!DNL Live Search] sincroniza dados de catálogo e indexa produtos em segundo plano.

1. Instale as atualizações.

   ```bash
   bin/magento setup:upgrade
   ```

1. Verifique se os [indexadores](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/tools/index-management) a seguir estão definidos como &quot;Atualizar por Agendamento&quot;:

   - Feed do produto
   - Feed de variante de produto
   - Feed de atributos do catálogo
   - Feed de preços do produto
   - Feed de dados do site de escopos
   - Feed de dados dos grupos de clientes dos escopos
   - Feed de categorias
   - Feed de permissões de categoria

Depois de verificar os indexadores, a próxima etapa é [configurar as chaves de API](#configure).

>[!TAB Instância do Commerce existente]

Siga estas instruções se estiver instalando o [!DNL Live Search] em uma instância existente do Commerce.

>[!NOTE]
>
>A configuração *Admin* > _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > **[!UICONTROL Live Search]** > **[!UICONTROL Storefront Features]** > **[!UICONTROL Enable Product Listing Widgets]** controla apenas os widgets da lista de produtos. Não há configuração de *Administrador* para desabilitar a experiência completa de vitrine de [!DNL Live Search] (como o popover de pesquisa). Use os comandos do módulo CLI neste procedimento para manter a pesquisa de vitrine existente ativa enquanto configura o [!DNL Live Search].

1. Confirme se os [trabalhos do cron](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) e os [indexadores](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/tools/index-management) estão em execução.

1. Use o Composer para adicionar o módulo Live Search ao seu projeto:

   ```bash
   composer require magento/live-search --no-update
   ```

1. Atualize as dependências e instale a extensão:

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. Desabilite os módulos de vitrine [!DNL Live Search], mantendo `Magento_LiveSearchAdapter` habilitado.

   ```bash
   bin/magento module:disable Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   O [!DNL Elasticsearch] continua gerenciando solicitações de pesquisa da loja enquanto o serviço do [!DNL Live Search] sincroniza dados de catálogo e indexa produtos em segundo plano. Manter a `Magento_LiveSearchAdapter` habilitada não alterna a pesquisa de vitrine para [!DNL Live Search]; o módulo só precisa permanecer habilitado para que as dependências do mecanismo de pesquisa da Commerce continuem a ser resolvidas corretamente.

   >[!IMPORTANT]
   >
   >Mantenha o `Magento_LiveSearchAdapter` habilitado durante esta fase, mesmo que ele tenha sido [descontinuado](release-notes.md#live-search-400) a partir de [!DNL Live Search] 4.0.0. `Magento\Search\Model\EngineResolver` depende deste módulo estar habilitado, portanto, desabilitá-lo interrompe a pesquisa de vitrine existente com um erro `500`. `Magento_LiveSearchAdapter` também não pode ser desabilitado enquanto `Magento_LiveSearchMetrics` estiver habilitado, porque o `composer.json` do módulo `Magento_LiveSearchMetrics` declara uma dependência em `Magento_LiveSearchAdapter`. Você não precisa desabilitar `Magento_LiveSearchMetrics` para este fluxo de trabalho.

1. Instale as atualizações.

   ```bash
   bin/magento setup:upgrade
   ```

1. Verifique se os [indexadores](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/tools/index-management) a seguir estão definidos como &quot;Atualizar por Agendamento&quot;:

   - Feed do produto
   - Feed de variante de produto
   - Feed de atributos do catálogo
   - Feed de preços do produto
   - Feed de dados do site de escopos
   - Feed de dados dos grupos de clientes dos escopos
   - Feed de categorias
   - Feed de permissões de categoria

1. Habilite a extensão [!DNL Live Search] e desabilite [!DNL OpenSearch] (módulos Magento Elasticsearch e OpenSearch).

   ```bash
   bin/magento module:enable Magento_LiveSearchAdapter Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch6 Magento_Elasticsearch7 Magento_Elasticsearch8 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   >[!NOTE]
   >
   >[!DNL OpenSearch] e [!DNL Live Search] não podem ser habilitados na mesma instância do Commerce. O comando disable inclui a lista de módulos do Commerce que oferecem suporte ao OpenSearch. Se a instância do Commerce não tiver um módulo instalado, você verá um erro `module does not exist`.

1. Instale as atualizações.

   ```bash
   bin/magento setup:upgrade
   ```

Depois de verificar os indexadores, a próxima etapa é [configurar as chaves de API](#configure).

>[!ENDTABS]

## &#x200B;2. Configurar chaves de API {#configure}

A chave de API do Adobe Commerce e sua chave privada associada são necessárias para conectar o [!DNL Live Search] a uma instalação do Adobe Commerce. A chave de API é gerada e mantida na conta do detentor da licença [!DNL Commerce], que pode compartilhá-la com o desenvolvedor ou com o integrador de sistemas. Em seguida, o desenvolvedor poderá criar e gerenciar os Espaços de dados SaaS em nome do detentor da licença. Se você já tiver um conjunto de chaves de API, não será necessário gerá-las novamente.

Saiba como configurar suas chaves de API no artigo [Commerce Services Connector](../landing/saas.md).

## &#x200B;3. Sincronizar os dados do catálogo {#sync}

O [!DNL Live Search] move dados de catálogo para a infraestrutura SaaS da Adobe. Os dados são indexados e os resultados da pesquisa são enviados desse índice diretamente para a loja. Dependendo do tamanho e da complexidade, a indexação pode levar de 30 minutos a várias horas.

Para iniciar a sincronização inicial dos dados do catálogo com os serviços SaaS, execute os seguintes comandos nesta ordem:

```bash
bin/magento saas:resync --feed productattributes
bin/magento saas:resync --feed products
bin/magento saas:resync --feed scopesCustomerGroup
bin/magento saas:resync --feed scopesWebsite
bin/magento saas:resync --feed prices
bin/magento saas:resync --feed productoverrides
bin/magento saas:resync --feed variants
bin/magento saas:resync --feed categories
bin/magento saas:resync --feed categoryPermissions
```

Quando você executa esses comandos, a sincronização inicial dos dados do catálogo com os serviços SaaS é iniciada.

>[!WARNING]
>
>As operações de pesquisa e pesquisa de categoria não estão disponíveis durante a sincronização. O processo pode levar mais de uma hora, dependendo do tamanho do catálogo.

### Monitorar progresso da sincronização

{{$include /help/_includes/data-export/verify-commerce-service-data-sync.md}}

{{install-data-sync-feed-status}}

### Futuras atualizações do produto

Após a sincronização inicial, pode levar até 15 minutos para que atualizações de produtos incrementais sejam disponibilizadas para pesquisa na loja. Para saber mais, consulte [Streaming de Atualizações de Produto](indexing.md) na documentação de Indexação.

## &#x200B;4. Verifique se os dados foram exportados {#verify}

Você pode verificar os dados do catálogo exportados do Adobe Commerce no banco de dados e confirmar se os dados foram sincronizados com êxito no [!DNL Live Search] usando o espaço de trabalho do GraphQL [!DNL Live Search].

- No banco de dados, use consultas SQL para procurar entradas nas seguintes tabelas:

  - `cde_products_feed`
  - `cde_product_attributes_feed`

  >[!NOTE]
  >
  >Se você receber um erro `table does not exist`, procure entradas nas tabelas `catalog_data_exporter_products` e `catalog_data_exporter_product_attributes`. Estes nomes de tabela são usados em [!DNL Live Search] versões anteriores à 4.2.1.

- Use a [área de jogo do GraphQL](https://experienceleague.adobe.com/pt-br/docs/commerce/live-search/live-search-admin/graphql) com a consulta padrão (consulte a [referência do GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/) para obter mais detalhes) para verificar o seguinte:

  - A contagem de produtos retornada está próxima do que você espera da exibição da loja.
  - Os aspectos são retornados.

Para obter ajuda adicional, consulte [[!DNL Live Search] catálogo não sincronizado](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync) na Base de Dados de Conhecimento de Suporte.

## &#x200B;5. Configurar os dados {#configuredata}

A configuração correta dos dados do produto garante bons resultados de pesquisa para os clientes. Nesta seção, você ativa os widgets da lista de produtos e atribui categorias.

### Ativar widgets de lista de produtos

Quando você instala o [!DNL Live Search] 4.0.0+, o sistema ativa os widgets de lista de produtos por padrão. Quando os widgets são ativados, um componente de interface do usuário diferente é usado para os resultados da pesquisa e as páginas de listagem de produtos do navegador de categorias. Este componente da interface faz chamadas diretas à [API do Serviço de Catálogo](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search), o que resulta em tempos de resposta mais rápidos.

Se você tiver uma versão do [!DNL Live Search] anterior à 4.0.0+, deverá habilitar manualmente o Widget de listagem de produtos.

1. No *Admin*, vá para **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. Em **[!UICONTROL Live Search]**, selecione **[!UICONTROL Storefront Features]**.
1. Defina **[!UICONTROL Enable Product Listing Widgets]** como `Yes`.

   ![Habilitar Widgets de Listagem de Produtos](assets/ls-admin-enable-widget.png)

Quando você alterar essa configuração, a mensagem `Page cache is invalidated` será exibida. É necessário liberar o Cache da Magento para salvar a alteração.

1. Acesse a página [Gerenciamento de Cache](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/tools/cache-management) seguindo um destes procedimentos:

   - Clique no link **[!UICONTROL Cache Management]** na mensagem acima do espaço de trabalho.
   - Na barra lateral _Admin_, vá para **[!UICONTROL System]** > _[!UICONTROL Tools]_>**[!UICONTROL Cache Management]**.

1. Select a **Configuração** [!UICONTROL Cache Type] e clique em **[!UICONTROL Flush Magento Cache]**.

   As alterações na loja são imediatas depois de liberar o cache.

### Atribuir categorias

Os produtos retornados em [!DNL Live Search] devem ser atribuídos a uma [categoria](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/categories/categories). Na Luma, por exemplo, os produtos são colocados em categorias como &quot;Homens&quot;, &quot;Mulheres&quot; e &quot;Engrenagens&quot;. As subcategorias também estão configuradas para &quot;Topos&quot;, &quot;Fundos&quot; e &quot;Relógios&quot;. Essas atribuições de categoria melhoram a granularidade ao filtrar.

## &#x200B;6. Testar a conexão {#test}

Com seus dados de catálogo agora em SaaS, teste para garantir que os dados do produto sejam retornados nas seguintes situações:

- A caixa [!UICONTROL Search] retorna os resultados corretamente
- A pesquisa de categoria retorna os resultados corretamente
- Os aspectos estão disponíveis como filtros nas páginas de resultados da pesquisa

Se tudo funcionar corretamente, [!DNL Live Search] está instalado, conectado e pronto para uso.

Se você encontrar problemas na loja, verifique o arquivo `var/log/system.log` em busca de falhas de comunicação da API ou erros no lado dos serviços.

Para permitir [!DNL Live Search] por meio de um firewall, adicione `commerce.adobe.io` ao incluo na lista de permissões.

## &#x200B;7. Verificar se os eventos estão capturando dados {#capture}

Verifique se os eventos da loja implantados em seu site estão funcionando. Essa verificação é especialmente importante para implementações headless.

- Revise os [eventos](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search) necessários para [!DNL Live Search].
- Verifique se o [painel do Live Search](performance.md) está exibindo dados de seus ambientes de não produção.
- [Verificar coleção de eventos](https://developer.adobe.com/commerce/services/shared-services/storefront-events/collector/verify).

## &#x200B;8. Personalizar para sua loja {#customize}

Você instalou a extensão [!DNL Live Search], sincronizou, validou e configurou seus dados. A próxima etapa é garantir que os widgets do [!DNL Live Search] estejam de acordo com a aparência da sua loja.

Você pode estilizar os widgets popover e PLP definindo regras CSS personalizadas, conforme necessário. Consulte [Elementos Popover de estilo](storefront-popover.md#styling-popover-example) e [widget da página de listagem de produtos](plp-styling.md#styling-example).

Se você quiser estender a funcionalidade dos widgets, o código-fonte de cada um deles estará disponível em um repositório público.
Nesse cenário, você pode personalizar o JavaScript de acordo com suas necessidades e, em seguida, hospedar seu código personalizado no CDN. Este script personalizado se comunica com o serviço [!DNL Live Search] e retorna os resultados normalmente, permitindo que você controle a funcionalidade do widget.

- [repositório de widgets PLP](https://github.com/adobe/storefront-product-listing-page)
- [Pesquisar repositório de barras](https://github.com/adobe/storefront-search-as-you-type)

## Atualizando [!DNL Live Search] {#updating-live-search}

Antes de atualizar o [!DNL Live Search], verifique a versão do [!DNL Live Search] que está instalada usando o Composer.

```bash
composer show magento/module-live-search | grep version
```

Para atualizar [!DNL Live Search], execute o seguinte na linha de comando:

```bash
composer update magento/live-search --with-dependencies
```

Para atualizar para uma versão principal, como 3.1.1 para 4.0.0, edite o arquivo [!DNL Composer] `.json` raiz do projeto da seguinte maneira:

1. Se sua versão do `magento/live-search` instalada no momento for a `3.1.1` ou inferior, e você estiver atualizando para a versão `4.0.0` ou superior, execute o seguinte comando antes da atualização:

   ```bash
   bin/magento module:enable Magento_AdvancedSearch
   ```

   Para obter informações sobre a versão `magento/live-search` instalada no momento, execute o seguinte comando:

   ```bash
   composer show magento/live-search
   ```

1. Abra o arquivo raiz `composer.json` e procure por `magento/live-search`.

1. Na seção `require`, atualize o número da versão da seguinte maneira:

   ```json
   "require": {
      ...
      "magento/live-search": "^4.0",
      ...
    }
   ```

1. Salve `composer.json`. Em seguida, execute o seguinte a partir da linha de comando:

   ```bash
   composer update magento/live-search --with-dependencies
   ```

## Desinstalando [!DNL Live Search]

Para desinstalar o [!DNL Live Search], consulte [Desinstalar módulos](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/installation-guide/tutorials/uninstall-modules).

## [!DNL Live Search] pacotes

A extensão [!DNL Live Search] consiste nos seguintes pacotes:

| Pacote | Descrição |
| --- | --- |
| `module-live-search` | Permite que os comerciantes definam suas configurações de pesquisa para facetas, sinônimos, regras de consulta e assim por diante, além de fornecer acesso a um playground do GraphQL somente leitura para testar consultas do *Administrador*. |
| `module-live-search-storefront-popover` | Um popover &quot;pesquisar ao digitar&quot; substitui a pesquisa rápida padrão e retorna dados e miniaturas dos principais resultados da pesquisa. |
| `module-live-search-product-listing` | Fornece cobertura para os resultados de pesquisa e navegação (PLP) e inclui as áreas de faceta, classificação e cartão de produto na página. |
| `module-live-search-adapter` | **(A partir de [!DNL Live Search] 4.0.0, o adaptador de pesquisa foi [descontinuado](release-notes.md#live-search-400).)** Encaminha solicitações de pesquisa da loja para o serviço [!DNL Live Search] e renderiza os resultados na loja. <br />- Navegação de categoria - Roteamento de solicitações da [navegação superior](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/catalog/navigation/navigation-top) da loja para o serviço de pesquisa.<br />- Pesquisa global - Roteamento de solicitações do campo [pesquisa rápida](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/catalog/search/search) para o serviço [!DNL Live Search]. O campo de pesquisa rápida está localizado no canto superior direito da página da loja. |

## [!DNL Live Search] dependências

O metapackage [!DNL Composer] para instalar a extensão [!DNL Live Search] inclui as seguintes dependências de módulo.

- `magento/module-saas-catalog`
- `magento/module-saas-category`
- `magento/module-saas-category-permissions`
- `magento/module-saas-product-override`
- `magento/module-saas-product-variant`
- `magento/module-saas-price`
- `magento/module-saas-scopes`
- `magento/module-bundle-product-data-exporter`
- `magento/module-catalog-inventory-data-exporter`
- `magento/module-catalog-url-rewrite-data-exporter`
- `magento/module-configurable-product-data-exporter`
- `magento/module-parent-product-data-exporter`
- `magento/module-gift-card-product-data-exporter`
- `magento/module-bundle-product-override-data-exporter`
- `data-services`
- `services-id`

## Conceitos avançados

As seções a seguir fornecem tópicos mais avançados ao usar [!DNL Live Search] e [!DNL Catalog Service].

### Endpoint

[!DNL Live Search] se comunica através do ponto de extremidade em `https://catalog-service.adobe.io/graphql`.

Como [!DNL Live Search] não tem acesso ao banco de dados completo do produto, as APIs principais do GraphQL do Commerce e do GraphQL [!DNL Live Search] não têm paridade completa.

A Adobe recomenda chamar as APIs SaaS diretamente — especificamente, o endpoint do Serviço de catálogo.

- Obter desempenho e reduzir a carga do processador, ignorando o processo de banco de dados/Graphql do Commerce
- Para obter desempenho e reduzir a carga do processador, chame [!DNL Live Search], [!DNL Catalog Service] e [!DNL Product Recommendations] de um único ponto de extremidade usando a federação [!DNL Catalog Service].

Para alguns casos de uso, talvez seja melhor chamar a [!DNL Catalog Service] para obter detalhes do produto e cenários semelhantes. Consulte a consulta do GraphQL [refineProduct](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/refine-product) para obter mais informações.

Se você tiver uma implementação headless personalizada, confira as [!DNL Live Search] implementações de referência:

- [Widget do PLP](https://github.com/adobe/storefront-product-listing-page)
- [Campo [!DNL Live Search]](https://github.com/adobe/storefront-search-as-you-type)

A coleta automática de dados de interação do usuário não funciona por padrão se você não usar os componentes padrão, como o Adaptador de pesquisa, os widgets do Luma ou os Widgets do AEM CIF. O Adobe AI usa esses dados coletados para um merchandising inteligente e para o rastreamento de desempenho. Para resolver esse problema, é necessário desenvolver uma solução personalizada para implementar essa coleção de dados de forma headless.

A última versão de [!DNL Live Search] já usa [!DNL Catalog Service].

### Suporte de idioma

Os widgets [!DNL Live Search] oferecem suporte aos seguintes idiomas:

|  |  |  |  |
|---|---|---|---|
| Idioma | Região | Código do idioma | Localidade da Magento |
| Búlgaro | Bulgária | bg_BG | bg_BG |
| Catalão | Espanha | ca_ES | ca_ES |
| Tcheco | República Checa | cs_CZ | cs_CZ |
| Dinamarquês | Dinamarca | da_DK | da_DK |
| Alemão | Alemanha | de_DE | de_DE |
| Grego | Grécia | el_GR | el_GR |
| Inglês | Reino Unido | en_GB | en_GB |
| Inglês | Estados Unidos | pt_BR | pt_BR |
| Espanhol | Espanha | es_ES | es_ES |
| Estoniano | Estônia | et_EE | et_EE |
| Basco | Espanha | eu_ES | eu_ES |
| Persa | Irã | fa_IR | fa_IR |
| Finlandês | Finlândia | fi_FI | fi_FI |
| Francês | França | fr_FR | fr_FR |
| Galego | Espanha | gl_ES | gl_ES |
| Hindi | Índia | hi_IN | hi_IN |
| Húngaro | Hungria | hu_HU | hu_HU |
| Indonésio | Indonésia | id_ID | id_ID |
| Italiano | Itália | it_IT | it_IT |
| Japonês | Japão | ja_JP | ja_JP |
| Coreano | Coreia do Sul | ko_KR | ko_KR |
| Lituano | Lituânia | lt_LT | lt_LT |
| Letão | Letônia | lv_LV | lv_LV |
| Norueguês | Noruega - Bokmal | nb_NO | nb_NO |
| Holandês | Holanda | nl_NL | nl_NL |
| Polonês | Polônia | pl_PL | pl_PL |
| Português | Brasil | pt_BR | pt_BR |
| Português | Portugal | pt_PT | pt_PT |
| Romeno | Romênia | ro_RO | ro_RO |
| Russo | Rússia | ru_RU | ru_RU |
| Sueco | Suécia | sv_SE | sv_SE |
| Tailandês | Tailândia | th_TH | th_TH |
| Turco | Turquia | tr_TR | tr_TR |
| Chinês | China | zh_CN | zh_Hans_CN |
| Chinês | Taiwan | zh_TW | zh_Hant_TW |

Se o widget detectar que a configuração de idioma do administrador do Commerce corresponde a um idioma suportado, o padrão será esse idioma. Caso contrário, o widget usará o inglês como padrão. No Admin, a configuração de idioma é definida navegando até _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > _[!UICONTROL General]_> [!UICONTROL Country Options].

Os administradores também podem definir o idioma do [índice de pesquisa](settings.md#language), para ajudar a garantir melhores resultados de pesquisa.

### Repositório de código do widget

O código do widget página da listagem de produtos e do widget de campo [!DNL Live Search] está disponível para download no GitHub.

Os desenvolvedores que têm acesso ao código podem personalizar o funcionamento e a aparência. Eles hospedam o código em seus próprios servidores, mas ainda usam o serviço [!DNL Live Search].

- [Widget do PLP](https://github.com/adobe/storefront-product-listing-page)
- [Barra de pesquisa](https://github.com/adobe/storefront-search-as-you-type)

### Extensão Data Export

Depois que [!DNL Live Search] é habilitado, a extensão Exportação de Dados sincroniza os dados do Commerce entre o aplicativo Commerce e [!DNL Live Search]. Esse processo garante que os dados mais atuais do Commerce estejam disponíveis na loja. No Admin, você pode verificar o status da sincronização usando o painel Gerenciamento de dados. Você pode gerenciar e solucionar problemas do processo de exportação de dados usando a CLI e os logs do Commerce. Para obter detalhes, consulte o [Guia de Exportação de Dados](../data-export/overview.md).

### Inventory management

O [!DNL Live Search] oferece suporte aos recursos do [Inventory management](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/inventory/introduction) no Commerce. Para habilitar o suporte completo, você deve [atualizar](install.md#updating-live-search) o módulo de dependência `commerce-data-export` para a versão 102.2.0+.

[!DNL Live Search] retorna um valor booleano observando se um produto está disponível no Inventory management, mas não contém informações sobre qual origem tem o estoque.

### Indexador de preços

[!DNL Live Search] clientes podem usar o [indexador de preços SaaS](../price-index/price-indexing.md), que fornece atualizações de alteração de preço e tempo de sincronização mais rápidos.

### Suporte de preço

Os widgets [!DNL Live Search] são compatíveis com a maioria, mas não com todos os tipos de preços aceitos pelo Adobe Commerce.

Atualmente, os preços básicos são suportados. Os preços avançados que não são compatíveis são:

- Custo
- Preço Mínimo Anunciado

Examine a [API Mesh](../catalog-service/mesh.md) para cálculos de preço mais complexos.

O formato de preço oferece suporte à definição de configuração de localidade na instância do Commerce: *Lojas* > Configurações > *Configuração* > Geral > *Geral* > Opções Locais > Localidade.

### Suporte a vitrine headless

Opcionalmente, instale o módulo `module-data-services-graphql` que expande a cobertura de GraphQL existente do aplicativo para incluir campos necessários para a coleta de dados comportamentais da loja.

```bash
composer require magento/module-data-services-graphql
```

Esse módulo adiciona contextos adicionais às consultas do GraphQL:

- `dataServicesStorefrontInstanceContext`
- `dataServicesMagentoExtensionContext`
- `dataServicesStoreConfigurationContext`

### Suporte B2B

[!DNL Live Search] dá suporte à [funcionalidade B2B](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/b2b/guide-overview) com [limitações](boundaries-limits.md#b2b-and-category-permissions) adicionais.

### Suporte ao PWA

O [!DNL Live Search] funciona com o PWA Studio, mas os desenvolvedores da loja veem diferenças em comparação a outras implementações do Commerce, particularmente em determinados cenários orientados pela GraphQL e características de resposta.

- A implementação atual do PWA de [!DNL Live Search] requer mais tempo de processamento para retornar resultados de pesquisa do que [!DNL Live Search] com a loja nativa do Commerce.
- [!DNL Live Search] no PWA não oferece suporte a [manipulação de eventos](https://developer.adobe.com/commerce/services/shared-services/storefront-events/sdk/). Como resultado, os relatórios de pesquisa e o merchandising inteligente não funcionam nas vitrines do PWA.
- Ao usar o [PWA Studio](https://developer.adobe.com/commerce/pwa-studio/), o GraphQL não oferece suporte à filtragem diretamente em `description`, `name`, `short_description`, mas esses campos podem ser retornados com um filtro mais geral.

Para usar o [!DNL Live Search] com o PWA Studio, os integradores também devem:

1. Instale o [livesearch-storefront-utils](https://www.npmjs.com/package/@magento/ds-livesearch-storefront-utils).
1. Defina o `environmentId` no objeto `storeDetails`.

   ```javascript
   const storeDetails: StoreDetailsProps = {
       environmentId: <Storefront_ID>,
       websiteCode: "base",
       storeCode: "main_website_store",
       storeViewCode: "default",
       searchUnitId: searchUnitId,
       config: {
           minQueryLength: 5,
           pageSize: 8,
           currencySymbol: "$",
           },
       };
   ```

### Cookies

Para melhorar a funcionalidade de pesquisa, o [!DNL Live Search] coleta dados de interação do usuário e armazena essas informações em cookies do navegador. Essa coleta de dados exige o consentimento do usuário quando as restrições de cookie são ativadas. [!DNL Live Search] e [!DNL Product Recommendations] compartilham o mesmo mecanismo de coleta de dados e tratamento de cookies. Para obter mais informações sobre restrições de cookies e conformidade com a privacidade, consulte [Manipular restrições de cookies](../product-recommendations/setting-cookie.md).
