---
title: Notas de versão do [!DNL SaaS Data Export Extension]
description: As informações da versão mais recente do [!DNL Data Export Extension] para Adobe Commerce.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Services, Release Notes
recommendations: noCatalog
exl-id: 8ae51d3d-8c12-4607-b7e5-985033143a84
TQID: 'https://experienceleague.adobe.com/l3Z3-ncMTQ3j-4s6xL9X8ZYtlBHqzhBfMLc2jL4Kv6A'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: f87a3d1cd1e8c0923fcf2dc5a763a5c1da4f1251
workflow-type: tm+mt
source-wordcount: '3867'
ht-degree: 0%
---
# Notas de versão do [!DNL SaaS Data Export Extension]

Essas notas de versão descrevem as versões mais recentes da extensão [!DNL SaaS data export]. O suporte é fornecido para a versão principal atual lançada. As notas de versão para versões mais antigas são fornecidas para referência.

As atualizações incluem:

![Novos](../assets/new.svg) Novos recursos
![Correção](../assets/fix.svg) Correções e melhorias
![Bug](../assets/bug.svg) Problemas conhecidos

>[!NOTE]
>
>A extensão [!DNL SaaS data export] é uma coleção de módulos instalados automaticamente com [!DNL Live Search], [!DNL Product Recommendations] e [!DNL Catalog Service]. Você pode verificar a versão instalada em seu sistema usando o [!DNL Composer]. Em alguns casos, você pode querer atualizar a extensão de exportação de dados no seu sistema para coletar correções ou novos recursos sem atualizar a versão do Serviço do Commerce.

## Versões de 2026 {#release-notes-2026}

### Versão 103.6.4

_16 de dezembro de 2026_

![Correção](../assets/fix.svg) Corrigida uma condição que causava a falha da compilação da injeção de dependência. <!--MDEE-1501-->

### Versão 103.6.3

_9 de dezembro de 2026_

![Correção](../assets/fix.svg) adicionada a capacidade de definir e gerenciar atributos de categoria personalizados com o Administrador. <!--MDEE-1463-->
![Correção](../assets/fix.svg) da manipulação de preço de camada corrigida quando tipos de desconto diferentes são aplicados. <!--MDEE-1494-->
![Correção](../assets/fix.svg) Atualizações fixas de disponibilidade de produto ao alternar estoques. <!--MDEE-729-->

### Versão 103.6.2

_4 de dezembro de 2026_

![Correção](../assets/fix.svg) **Aprimoramento da validação de URL para solicitações de API.** Essa correção reduz o risco de as credenciais serem expostas a destinos não intencionais. <!--MDEE-1495-->

### Versão 103.6.1

_16 de novembro de 2026_

![Correção](../assets/fix.svg) Removeu os módulos `InventoryDataExporter` e `SaaSInventory`. Como resultado, alguns dados relacionados ao inventário não são mais exportados. <!--MDEE-1482-->
![Corrigir](../assets/fix.svg) Remover metapackages obsoletos. <!--MDEE-1197-->

### Versão 103.6.0

_21 de outubro de 2026_

![Novos](../assets/new.svg) **Atributos de resumo de revisão do produto** adicionados atributos de produto gerenciados pelo sistema para contagem de revisão aprovada (`ac_review_count`) e classificação média (`ac_rating_summary`). Quando a sincronização de resumo de revisão está habilitada, esses valores são exportados para o Serviço de catálogo para que as vitrines possam exibir contagens de revisão e classificações de estrelas. <!--MDEE-1414-->

### Versão 103.5.2

_19 de outubro de 2026_

![Correção](../assets/fix.svg) **Identificação de categoria consistente**—Identificação de feed de categoria restaurada usando a ID de categoria e o código de exibição de armazenamento na [API GraphQL do Serviço de Catálogo para Serviços da Loja](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/){page="_blank"} com suporte no Adobe Commerce as a Cloud Service, Adobe Commerce na Nuvem e no local. Esta atualização impede que a categoria seja movida e que as categorias sejam marcadas incorretamente como excluídas. <!--MDEE-1473-->

![Correção](../assets/fix.svg) **Processamento de opção de atributo confiável no PHP 8.5**—Correção de valor de opção de atributo fixo para evitar erros de exportação de feed de produto quando os rótulos de opção referenciam uma loja ausente. <!--MDEE-1472-->

![Correção](../assets/fix.svg) **Sincronização de produto configurável confiável no PHP 8.5**—Correção de um problema onde valores de atributo filho nulos impediam que produtos configuráveis fossem sincronizados corretamente. <!--MDEE-1474-->

### Versão 103.5.1

_14 de outubro de 2026_

![Correção](../assets/fix.svg) **O tipo de atributo Número agora está disponível ao criar atributos de produto na interface do Administrador**. Este atributo permite a classificação numérica e a filtragem de intervalo no Live Search. <!--MDEE-1416 -->

### Versão 103.5.0

_13 de outubro de 2026_

![Correção](../assets/fix.svg) **Visibilidade de atributo precisa nos metadados exportados**-Correção de um problema em que o campo de visibilidade de atributo exportava a configuração Visibilidade de administrador em vez da configuração Visibilidade de vitrine. Os serviços do Connected Commerce agora recebem a visibilidade correta para cada atributo. <!--MDEE-932-->

![Novos](../assets/new.svg) **Filtros de intervalo para atributos numéricos de produto** - Atributos de produto atualizados para dar suporte ao tipo de entrada **Número**. Esse tipo de entrada se aplica a atributos que armazenam valores decimais, incluindo números negativos, sem exibir um símbolo de moeda. Eles são exportados com metadados que permitem que [!DNL Live Search] gere aspectos de intervalo, para que os compradores possam filtrar por medidas como a temperatura operacional. <!--MDEE-1416-->

![Correção](../assets/fix.svg) **Valores consistentes de atributo de preço personalizado** - Os valores de atributo de preço personalizado agora são exportados com duas casas decimais, na moeda padrão do armazenamento, portanto a formatação de preço na loja corresponde ao formato de dados de preço.<!--MDEE-1459-->

### Versão 103.4.35

_17 de setembro de 2026_

![Correção](../assets/fix.svg) Atualizações para dar suporte à integração do Adobe Commerce Optimizer com o Adobe Commerce.<!--MDEE-1464-->

### Versão 103.4.34

_2 de setembro de 2026_

![Correção](../assets/fix.svg) Atualizações para dar suporte à integração do Adobe Commerce Optimizer com o Adobe Commerce.<!--MDEE-1417-->

### Versão 103.4.33

_1º de setembro de 2026_

![Correção](../assets/fix.svg) **Ressincronizações mais rápidas para catálogos de várias lojas**-Os feeds de produtos e categorias agora filtram por exibição de loja antes de extrair dados, em vez de extrair cada exibição de loja e descartar os resultados irrelevantes posteriormente. Essa atualização melhora significativamente o desempenho da ressincronização para catálogos com muitas exibições de loja, especialmente ao usar o Adobe Commerce Optimizer. <!--MDEE-1441-->

### Versão 103.4.32

_25 de agosto de 2026_

![Novas](../assets/new.svg) **Opções personalizáveis incluídas no feed de produto** - As opções personalizáveis de produto, como amostras de cores, seleções de tamanho ou campos de personalização, agora são exportadas como um atributo de produto `customizable_options`. O atributo inclui o título de cada opção, se necessário, e seus valores disponíveis, para que os serviços conectados da Commerce possam exibir dados de opções personalizáveis precisos na loja. <!--MDEE-1029-->

![Correção](../assets/fix.svg) **Sincronização de permissões de categoria confiáveis**-Correção de um problema em que o feed de permissões de categoria não sincronizava totalmente para configurações sem uma ID de site, resultando em erros de sincronização. <!--MDEE-1411-->

### Versão 103.4.31

_7 de agosto de 2026_

![Correção](../assets/fix.svg) **Reduzir processamento desnecessário**-A extensão Exportação de Dados SaaS agora ignora a indexação para reduzir o processamento desnecessário se o Commerce Services Connector não estiver configurado. <!--MDEE-1413-->
![Correção](../assets/fix.svg) Não use row_id. <!--MDEE-830-->

### Versão 103.4.30

_10 de julho de 2026_

![Correção](../assets/fix.svg) Corrigido o filtro de grade de status de feed por recurso de ID na página Status de sincronização de feed de dados no Administrador do Commerce para que os registros de feed correspondentes sejam exibidos corretamente ao filtrar por ID de feed. <!--MDEE-1396-->
![Novo](../assets/new.svg) Adicionada uma opção `--force` ao comando `bin/magento saas:resync` para ressincronizar todos os feeds de dados selecionados mesmo quando já são exibidos como sincronizados, facilitando cenários completos de ressincronização e recuperação. <!--MDEE-1334-->

### Versão 103.4.29

_6 de julho de 2026_

![Correção](../assets/fix.svg) Correção de um problema em que a ordem dos links de produtos relacionados, de venda adicional e de venda cruzada no feed de produtos podia variar entre execuções, fazendo com que produtos inalterados fossem reenviados a cada execução de `bin/magento saas:resync --feed products`. Esses links agora são exportados em uma ordem consistente, de modo que os produtos são ressincronizados somente quando realmente são alterados. <!--MDEE-1391-->
![Correção](../assets/fix.svg) Corrigido um problema no qual o feed de preços enviava preços base completos em vez de preços de regras de catálogo para sites em fusos horários atrás de UTC (por exemplo, EUA e Canadá) durante as primeiras horas da manhã em UTC. Agora os preços da regra de catálogo são entregues corretamente, independentemente do fuso horário de um site. <!--MDEE-1401-->

### Versão 103.4.28

_11 de junho de 2026_

![Correção](../assets/fix.svg) **URLs de categoria precisas após atualizações agendadas**-Correção de um problema em que as alterações na URL da categoria agendada podiam deixar descrição duplicada ou obsoleta nos serviços Commerce conectados. Os links de navegação de categoria e categoria de produto agora mostram o URL atualizado após a aplicação da alteração.

### Versão 103.4.27

_4 de junho de 2026_

![Correção](../assets/fix.svg) **Os produtos do pacote permanecem visíveis após as atualizações simultâneas do catálogo**-Correção de um problema em que os produtos do pacote não apareciam na loja quando os produtos configuráveis e do pacote eram atualizados ao mesmo tempo. Depois de atualizar o `magento/module-data-exporter` para a versão 103.4.27, o feed de produtos é automaticamente agendado para ressincronização, a fim de corrigir as inconsistências de dados do pacote existentes no [!DNL Catalog Service], [!DNL Live Search] e outros serviços conectados da Commerce.
<!--MDEE-1379-->

### Versão 103.4.26

_2 de junho de 2026_

![Correção](../assets/fix.svg) **Atualizações de feed de produto após alterações de moeda** - Quando você altera as configurações de moeda da loja, os produtos afetados agora são enfileirados para exportação novamente, portanto o Live Search, o Serviço de Catálogo, as Recomendações de Produto e outros serviços conectados da Commerce exibem os preços atualizados. <!--MDEE-1376-->

![Correção](../assets/fix.svg) **As categorias secundárias refletem o status pai desabilitado**-Quando você desabilita uma categoria de nível superior, as categorias secundárias agora são exportadas como inativas, portanto, os serviços conectados da Commerce não tratam os produtos dessas categorias como detectáveis. <!--MDEE-1369-->

### Versão 103.4.25

_19 de maio de 2026_

![Correção](../assets/fix.svg) **Limpeza otimizada de dados de feed obsoletos** - Os registros de feed deixados por entidades excluídas agora são removidos com mais eficiência, reduzindo o uso do armazenamento do banco de dados.<!--MDEE-1355-->

### Versão 103.4.24

_5 de maio de 2026_

![Corrigir](../assets/fix.svg) **Solução de problemas mais fácil a partir de logs de exportação**-Muitos erros e avisos relacionados à exportação agora incluem códigos de log consistentes. Esses códigos ajudam a rastrear problemas mais rapidamente ao trabalhar com suporte ou documentação. Para obter detalhes, consulte a [Referência de códigos de log](troubleshooting/log-codes-reference.md).
<!--MDEE-1276-->

![Corrigir](../assets/fix.svg) **Ressincronização automática quando os rótulos de opção de atributo mudam**. A alteração dos rótulos de opção de atributo de produto para uma exibição da loja (incluindo atributos de seleção múltipla) agora enfileira os produtos afetados para exportação novamente, de modo que o Live Search, as Recomendações de Produto, o Serviço de Catálogo e outros serviços conectados da Commerce exibam os rótulos de faceta e filtro atualizados nas exibições do comprador. Anteriormente, as edições somente de rótulo podiam deixar catálogos SaaS mostrando texto obsoleto até que uma alteração mais ampla do produto acionasse uma sincronização.
<!--MDEE-1337-->

![Corrigir](../assets/fix.svg) **Status confiável e visibilidade quando os dados de escopo padrão estão ausentes**-A exportação de produtos lida com lacunas no escopo Admin padrão para que os serviços conectados tenham o comportamento correto de habilitação, desabilitação e visibilidade. Os valores específicos do armazenamento definidos ainda têm prioridade.

<!--MDEE-1341-->

![Correção](../assets/fix.svg) **Permissões de catálogo respeitadas em vários grupos de lojas**-Em configurações de lojas complexas, os produtos permitidos permanecem detectáveis no Live Search e em experiências relacionadas para os grupos de clientes certos, em vez de ficarem ocultos quando as regras de permissão entrarem em conflito.

<!--MDEE-1334-->

![Corrigir](../assets/fix.svg) **Aviso mais claro antes de uma redefinição de feed completa**-Usar `saas:resync` com a opção `--cleanup-feed` agora explica que o estado de exportação local é redefinido e o SaaS pode ficar fora de sincronia com o catálogo. Use essa opção somente para recriações completas do ambiente, não para a solução de problemas de rotina.


### Versão 103.4.23

_20 de abril de 2026_

![Correção](../assets/fix.svg) **Erros SQL resolvidos ao excluir atributos EAV estáticos**-O plug-in ProductAttributeDelete não gera mais erros SQL ao excluir atributos EAV estáticos, garantindo um gerenciamento de atributos mais suave e confiabilidade aprimorada do sistema. <!--MDEE-1336-->
![Correção](../assets/fix.svg) **Exportação de caminho de categoria fixo após movimentações de categoria**- Garante que o feed de categorias atualize corretamente o `url_path` quando uma categoria é movida para um pai diferente, evitando caminhos de categoria ausentes ou obsoletos nos serviços Commerce conectados.<!--MDEE-1331-->
![Correção](../assets/fix.svg) **Atualizações aprimoradas de categorias agendadas para produtos relacionados**. As atualizações agendadas de URLs de categorias agora afetam apenas as categorias desejadas, preservando a integridade dos dados e evitando alterações não intencionais em produtos relacionados. Agora, as alterações agendadas no URL da categoria são refletidas corretamente nos dados exportados, mantendo a navegação da loja e os serviços vinculados alinhados com seu catálogo atual.
<!--MDEE-1321-->

### Versão 103.4.22

_13 de abril, 2026_

![Correção](../assets/fix.svg) **Sincronização de dados aprimorada**

- Correção de um problema em que os produtos excluídos não eram removidos corretamente dos serviços conectados da Commerce se o serviço de exportação não estivesse disponível durante a exclusão. As operações de nova tentativa e ressincronização agora garantem que os produtos excluídos sejam refletidos corretamente no SaaS. <!--MDEE-1319-->
- As entidades de catálogo (produtos e categorias) agora podem ser exportadas para serviços conectados do Commerce mesmo se os valores de atributo estiverem ausentes na exibição da loja do administrador. Isso melhora a compatibilidade com extensões de terceiros e reduz os erros de exportação devido à falta de valores padrão. <!--MDEE-1333-->

![Correção](../assets/fix.svg) Resolveu um erro na página Status de Sincronização do Feed de Dados que poderia ocorrer quando os registros de feed continham dados inesperados ou ausentes. O sistema agora lida normalmente com esses casos, melhorando a estabilidade e evitando falhas. Se você estiver usando o Adobe Commerce Optimizer Connector para sincronizar dados do Adobe Commerce com o Adobe Commerce Optimizer, atualize para o [Adobe Commerce Optimizer Connector versão 1.0.11](https://experienceleague.adobe.com/pt-br/docs/commerce/aco-optimizer-connector/release-notes) ou posterior para a correção.<!--MDEE-1327-->

### Versão 103.4.21

_2 de abril de 2026_

![Correção](../assets/fix.svg) **Aprimoramento da confiabilidade da ressincronização manual do indexador de permissões de categoria**-Correção de um problema em que a execução de indexadores em uma determinada ordem poderia fazer com que alguns produtos se tornassem temporariamente invisíveis. O sistema agora impõe a ordem correta e aciona automaticamente uma ressincronização completa quando necessário, garantindo que todos os produtos permaneçam visíveis após as operações manuais de reindexação. <!--MDEE-1332-->

### Versão 103.4.20

_5 de março de 2026_

![Correção](../assets/fix.svg) Compatibilidade garantida com versões futuras do PHP ao atualizar o processo do índice do Feed do Produto para evitar o uso obsoleto de nulo como um deslocamento de matriz. Isso melhora a estabilidade durante a indexação.<!--MDEE-1306-->

![Correção](../assets/fix.svg) Sincronização aprimorada do feed de produto para dados de categoria — Agora, ao atualizar uma URL de categoria na interface do Administrador do Commerce, o feed de produtos é atualizado automaticamente para refletir o novo caminho de categoria. Nenhuma ação manual é necessária e os resultados da pesquisa de produtos estão sempre atualizados após uma alteração de URL de categoria.<!--MDEE-1294-->

### Versão 103.4.19

_6 de fevereiro de 2026_

![Correção](../assets/fix.svg) Resolveu um problema em que o comando `di:compile` falhava no PHP 8.5. O processo de compilação agora é concluído com êxito, garantindo a compatibilidade com a versão mais recente do PHP.<!--MDEE-1299-->

### Versão 103.4.18

_2 de fevereiro de 2026_

![Correção](../assets/fix.svg) Corrigido um problema em que os lotes de itens podiam exceder o limite permitido durante as atualizações, causando `items_limit_exceeded` erros ao sincronizar dados com os [serviços da Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/home) ou o [Adobe Commerce Optimizer](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/setup/data-sync). <!--MDEE-1264-->

![Correção](../assets/fix.svg) Confiabilidade aprimorada das exportações de dados de produtos ao adicionar lógica para registrar itens com falha durante a coleção de opções de produtos agrupados. <!--CCSAAS-4458-->

### Versão 103.4.17

_5 de janeiro de 2026_

![Correção](../assets/fix.svg) Atualizada a extensão de exportação de dados (`magento/module-data-exporter`) para remover a dependência `magento/module-analytics`, que não é mais necessária.<!--MDEE-1260-->

![Correção](../assets/fix.svg) Corrigido um problema no qual a atualização dos preços de camada de um produto não removia valores antigos, resultando em entradas de preços de camada duplicadas ou desatualizadas. Agora, somente os preços da camada atual são mostrados após as atualizações. <!--MDEE-1157-->

![Correção](../assets/fix.svg) Corrigido um problema no qual os produtos com preço de $0 ou desconto de 100% não eram exibidos gratuitamente na loja. Os preços da loja e do carrinho agora são consistentes. <!--MDEE-1159-->

![Correção](../assets/fix.svg) Compatibilidade com o Symfony 7.4 LTS adicionada às extensões de exportação de dados para oferecer suporte a atualizações e integrações futuras. <!--MDEE-1272-->

## Versões anteriores

### Versão 103.4.16

_24 de novembro de 2025_

![Correção](../assets/fix.svg) Resolveu um problema em que determinados indexadores falharam ao alternar para o modo `Update On Schedule` durante a instalação ou atualização devido à falta de implementações de ActionInterface em vários indexadores. Essa correção garante que a instalação e a atualização da extensão sejam bem-sucedidas sem encontrar erros relacionados ao indexador. <!--MDEE-1235-->

### Versão 103.4.15

_22 de outubro de 2025_

![Novo](../assets/new.svg) Adicionado suporte para a extensão Status de Sincronização de Feed de Dados para monitorar e solucionar problemas de transferências de dados de [!DNL Adobe Commerce] para serviços conectados ([!DNL Catalog Service], [!DNL Live Search] e [!DNL Product Recommendations]). Para obter detalhes sobre como instalar e usar essa extensão, consulte [Monitoramento do Status de Sincronização do Feed de Dados](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status) no *Guia de Administração do Commerce*. <!--MDEE-954-->

### Versão 103.4.14

_10 de outubro de 2025_

![Correção](../assets/fix.svg) Resolveu um problema em que o trabalho [indexador mview](https://developer.adobe.com/commerce/php/development/components/indexing/#mview) poderia falhar se a tabela `cde_product_overrides_feed_cl` estivesse ausente. A correção garante uma reindexação estável e evita falhas de trabalho relacionadas a essa tabela em ambientes de vários locatários. <!--MDEE-1175-->

### Versão 103.4.13

_24 de setembro de 2025_

![Correção](../assets/fix.svg) Corrigido um problema no qual a edição das configurações da Web fazia com que o Índice de Feed do Produto fosse redefinido. <!--MDEE-1154-->

![Correção](../assets/fix.svg) resolveu um problema em que opções e variantes de produtos agrupados podiam aparecer várias vezes na resposta do serviço de Catálogo, especialmente para produtos atribuídos a várias lojas ou sites. Com essa correção, cada opção/variante do pacote agora é retornada apenas uma vez por produto, garantindo exibições precisas e consistentes de vitrines para comerciantes e clientes. <!--MDEE-1167-->

### Versão 103.4.12

_18 de setembro de 2025_

![Correção](../assets/fix.svg) Corrigido um problema no qual a Página de Detalhes do Produto (PDP) não exibia descontos de regra de preço de catálogo quando havia preços de grupo de clientes presentes. O PDP agora mostra corretamente o preço mais baixo.<!--MDEE-1158-->

### Versão 103.4.11

_29 de agosto de 2025_

![Novo](../assets/new.svg) [!BADGE PaaS somente]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."}
Foi adicionado suporte para atributos de produto adicionais para incluir classe de imposto, conjunto de atributos e dados de inventário das configurações de produto da Commerce no feed de produto. Os clientes que quiserem incluir esses atributos em feeds de exportação de produtos devem adicionar o módulo Atributos de produto extras aos seus projetos do Adobe Commerce. Consulte [Adicionar classe de imposto, conjunto de atributos e atributos de inventário](add-tax-attribute-set-inventory-attributes.md).<!--MDEE-1135-->

![Correção](../assets/fix.svg) resolveu um problema que causava a sincronização incorreta de atualizações de produtos excluídos se um erro ocorresse durante um índice de produto completo. Agora, todas as exclusões de produtos são sincronizadas corretamente, mesmo que ocorra um erro durante o processo de indexação. <!--MDEE-1144-->

### Versão 103.4.10

_18 de agosto de 2025_

![Correção](../assets/fix.svg) Corrigido um problema no qual o tipo incorreto (`text` em vez de `OBJECT`) era retornado para alguns atributos criados dinamicamente. Agora, as informações do tipo correto são retornadas consistentemente, eliminando a necessidade de ressincronizações manuais ou soluções alternativas.<!--MDEE-1131-->

![Correção](../assets/fix.svg) Corrigido um problema no qual a coleta de dados do produto durante sincronizações parciais podia falhar devido a erros no provedor de inventário LowStock. Essa correção garante que os dados do produto sejam exportados de forma confiável e que nenhuma ID de produto seja ignorada devido a erros relacionados ao LowStock.<!--MDEE-1132-->

### Versão 103.4.9

_13 de agosto de 2025_

![Correção](../assets/fix.svg) Corrigido um problema em que os feeds de preços de produtos não eram gerados novamente quando um produto era excluído ou quando o SKU do produto era alterado.<!--MDEE-1125-->

![Correção](../assets/fix.svg) Processamento de atualização de produto aprimorado para garantir que as alterações sejam refletidas com precisão ao atualizar um produto recém-criado com o mesmo SKU de um produto excluído anteriormente. A sincronização do produto agora usa corretamente as IDs do produto atualizadas, garantindo uma exportação de dados precisa e confiável.<!--MDEE-1126-->

![Correção](../assets/fix.svg) Corrigido um problema no qual o Serviço de Catálogo retornava dados de variante desatualizados para produtos configuráveis, garantindo que os eventos de atualização de produto fossem publicados após as exclusões de atributos.<!--MDEE-1127-->

### Versão 103.4.8

_6 de agosto de 2025_

![Novo](../assets/new.svg) Foram adicionadas informações de preço de camada ao feed de preços. <!--MDEE-1070-->

![Correção](../assets/fix.svg) A extensão Exportador de Dados agora exporta corretamente os preços de seleção de pacotes no escopo do site, garantindo que os preços da loja reflitam valores precisos com base na configuração de &quot;Escopo de Preço de Catálogo&quot;.<!--MDEE-1115-->

![Correção](../assets/fix.svg) Anteriormente, os produtos eram sincronizados com um status `lowStock=true` incorreto ao usar o Inventory management (Inventory management de várias origens) com configuração de limite. Esse problema foi corrigido para garantir um relatório preciso de estoque baixo.<!--MDEE-1113-->

### Versão 103.4.7

_22 de julho de 2025_

![Correção](../assets/fix.svg) Remoção de tabelas obsoletas que armazenavam permissões de categoria para produtos. <!--MDEE-1065-->

### Versão 103.4.6

_20 de junho de 2025_

![Correção](../assets/fix.svg) Exporte dados de produto baixáveis do Adobe Commerce usando o atributo `ac_downloadable` para usar com o Adobe Commerce Optimizer. <!--MDEE-1043-->

![Correção](../assets/fix.svg) Correção de erro crítico de instalação para a versão 2.4.4 do Adobe Commerce. <!--MDEE-1074-->

### Versão 103.4.5

_27 de maio de 2025_

A ![nova](../assets/new.svg) exportação de dados SaaS agora oferece suporte ao tipo de produto `giftcard` da Adobe Commerce. No feed de dados, os produtos de cartão-presente são exportados como produtos simples com o tipo de atributo de produto `ac_giftcard`. <!--MDEE-1042-->

![Correção](../assets/fix.svg) Relatórios de erros de exportação de dados aprimorados. Os logs agora incluem mensagens de erro mais detalhadas, incluindo detalhes técnicos originais para facilitar a depuração e o rastreamento de erros. <!--MDEE-1064-->

### Versão 103.4.4

_15 de maio de 2025_

![Novo](../assets/new.svg) Adicionou uma mensagem de aviso que é exibida quando o argumento `cleanup-feed` é adicionado ao comando da CLI `saas:resync`. A opção `--cleanup-feed` deve ser usada com cuidado e somente em cenários específicos, como após a limpeza do ambiente ou com a opção `--dry-run`. Usá-lo em outros casos pode levar à perda de dados e a problemas de sincronização. <!--MDEE-1047-->

![Correção](../assets/fix.svg) adicionou o `x-request-id` da resposta do servidor para melhorar a rastreabilidade. <!--MDEE-1041-->

![Correção](../assets/fix.svg) Corrigido um problema no qual o status de sincronização não era salvo para todo o lote de feeds, o que resultava em ressincronização desnecessária. <!--MDEE-1049-->

![Correção](../assets/fix.svg) Corrigiu um problema onde todos os feeds no lote de feeds eram ignorados durante a sincronização se um feed contivesse um erro. <!--MDEE-976-->

![Correção](../assets/fix.svg) Suporte adicionado para dimensões no indexador de permissões de categoria. <!--MDEE-654-->

### Versão 103.4.3

_22 de abril, 2025_

![Correção](../assets/fix.svg) Resolveu um problema em que os produtos eram ignorados durante o processo de exportação de dados devido à falta de atributos EAV. <!--MDEE-970-->

### Versão 103.4.2

_16 de abril de 2025_

![Correção](../assets/fix.svg) Adicionada a capacidade de coletar cargas de entidade no `saas-export.log` ao executar a ressincronização de teste usando o comando `saas:resync --dry-run` com a variável de ambiente `EXPORTER_EXTENDED_LOG=1`. <!--MDEE-1023-->

### Versão 103.4.1

_10 de abril de 2025_

![Correção](../assets/fix.svg) Adicionou um prefixo às chaves de cache QueryXml para evitar conflitos de nomenclatura com outros módulos. <!--MDEE-1019-->

### Versão 103.4.0

_31 de março de 2025_

![Correção](../assets/fix.svg) O feed de substituições do produto não envia mais permissões se o produto não estiver atribuído a uma categoria.<!--MDEE-449-->

### Versão 103.3.21

_11 de março de 2025_

![Nova](../assets/new.svg) Adicionada funcionalidade para sincronizar parcialmente os feeds do `products`, `productOverrides` e `productAttributes` com base em uma lista especificada de SKUs de produtos. Use a nova funcionalidade adicionando a opção `--by-ids` ao comando da CLI resync: <!--MDEE-606-->

```shell
bin/magento saas:resync --feed=<FEED_NAME> --by-ids='<SKU1>,<SKU2>,<SKU3>'
```

![Correção](../assets/fix.svg) Reduziu possíveis problemas de compatibilidade com o PHP 8.4 ao solucionar funcionalidades obsoletas. <!--MDEE-1002-->

### Versão 103.3.20

_28 de fevereiro de 2025_

![Correção](../assets/fix.svg) Corrigiu erros `BulkException` não rastreáveis em `cron.log`, melhorando as mensagens de erros relacionados a falhas no trabalho cron de Exportação de Dados de Catálogo.<!--MDEE-966-->

![Correção](../assets/fix.svg) Desempenho aprimorado do processo de ressincronização de produtos em instâncias com um alto número de exibições de loja. <!--MDEE-974-->

### Versão 103.3.19

_13 de fevereiro de 2025_

![Correção](../assets/fix.svg) atualizou a extensão de exportação de dados para melhorar a extensibilidade dos feeds. <!--MDEE-936-->

![Correção](../assets/fix.svg) O processador de exportação de dados agora verifica o status do indexador antes de uma ressincronização completa para evitar perda acidental de dados na tabela de feed.

### Versão 103.3.18

_28 de janeiro de 2025_

![Correção](../assets/fix.svg) As atualizações de preparo das entidades de produto e categoria agora são acionadas corretamente nas atualizações de dados da Exportação de Dados.<!--MDEE-963-->

### Versão 103.3.17

_20 de janeiro de 2025_

![Correção](../assets/fix.svg) Compatibilidade adicionada para PHP 8.4. <!--MDEE-941-->

### Versão 103.3.16

_6 de janeiro de 2025_

![Correção](../assets/fix.svg) Os valores de opção podem estar vazios para produtos configuráveis para várias exibições de loja. <!--MDEE-926-->

### Versão 103.3.15

_12 de dezembro de 2024_

![Correção](../assets/fix.svg) Operação estável garantida de testes de integração em configurações mais antigas. <!--MDEE-869-->

![Correção](../assets/fix.svg) Parar de propagar opções de atributo desnecessárias. <!--MDEE-882-->

![Correção](../assets/fix.svg) Corrigida a mensagem de erro enviada ao log de exportação de dados quando a serialização de dados falhava. <!--MDEE-913-->

![Correção](../assets/fix.svg) Melhorou a confiabilidade de atualizações de produtos simples com cobertura de teste adicional. <!--MDEE-886-->

### Versão 103.3.14

_8 de outubro de 2024_

![Correção](../assets/fix.svg) O indexador exportador agora mantém o status correto para indexadores dependentes. Anteriormente, esses índices eram invalidados incorretamente e exigiam verificações e validação adicionais que retardavam o desempenho da indexação. <!--MDEE-866-->

### Versão 103.3.13

_1º de outubro de 2024_

![Correção](../assets/fix.svg) Desempenho aprimorado do processo de sincronização de dados ao adicionar um cache local para dados de opções de atributo.<!--MDEE-864-->

### Versão 103.3.12

_25 de setembro de 2024_

![Correção](../assets/fix.svg) Resolveu um problema que aumentava o tempo de sincronização de produtos simples e virtuais. <!--MDEE-861-->

### Versão 103.3.11

_9 de setembro de 2024_

![Correção](../assets/fix.svg) O serviço de exportação de dados agora envia dados de preço especiais para produtos de pacote como uma porcentagem, corrigindo um problema anterior em que foi enviado como um preço final. <!--MDEE-854-->

![Correção](../assets/fix.svg) Atualizou a implementação do monólogo para compatibilidade com o Monólogo 3. <!--MDEE-858-->

### Versão 103.3.10

_26 de agosto de 2024_

![Correção](../assets/fix.svg) Correção de várias filtragens de análise para o feed de opções personalizadas do produto. <!--MDEE-842-->

![Correção](../assets/fix.svg) Feeds inválidos não são reenviados até que o valor de hash do feed seja alterado.<!--MDEE-848-->

### Versão 103.3.9

_22 de julho de 2024_

![Correção](../assets/fix.svg) Quando uma entidade é excluída, o sinalizador `deleted` agora é propagado para os feeds de serviço de escopo do site (`scopesWebsite`) e grupo de clientes (`scopesCustomerGroup`).<!--MDEE-839-->

### Versão 103.3.8

_17 de julho de 2024_

![Correção](../assets/fix.svg) As opções de configuração desabilitadas não são mais exportadas como opções ativas.<!--MDEE-812-->

![Correção](../assets/fix.svg) As opções e os valores agora são atualizados em um produto configurável quando alterações são feitas em um produto filho. <!--MDEE-835-->

![Novo](../assets/new.svg) Adição da capacidade de incluir dados de atributos do sistema adicionais no feed de atributos do produto.

### Versão 103.3.7

_25 de junho de 2024_

![Correção](../assets/fix.svg) Remoção de dependências desnecessárias do módulo InventoryDataExporter.

![Correção](../assets/fix.svg) Alteradas as versões necessárias dos módulos de inventário incluídos no módulo CatalogInventoryDataExporter para oferecer suporte à versão 2.4.4 do Adobe Commerce.

### Versão 103.3.6

_20 de junho de 2024_

![Correção](../assets/fix.svg) Corrigidos bloqueios que ocorriam durante a reindexação do feed no modo de vários threads. Agora as consultas são separadas em operações Inserir e Atualizar.

![Correção](../assets/fix.svg) Otimizou a consulta de preços para catálogos grandes com muitos sites.

![Novo](../assets/new.svg) Lógica de repetição adicionada para executar novamente transações com falha quando ocorrem bloqueios.

### Versão 103.3.5

_5 de junho de 2024_

![Correção](../assets/fix.svg) Definir dependência para a versão de exportação de dados compatível mais recente para o módulo comum SaaS.

![Correção](../assets/fix.svg) Substituiu a instância `ScopeConfig` por `ServiceConfigInterface` para dar suporte a diferentes configurações de serviço.

### Versão 103.3.4

_31 de maio de 2024_

![Correção](../assets/fix.svg) Adicionado suporte para log de auditoria de transferência de dados, adicionando um mecanismo para despachar um evento `data_sent_outside` sempre que os dados forem transmitidos da instância do Commerce para um serviço do Commerce. <!--MDEE-785-->

### Versão 103.3.3

_21 de maio de 2024_

A ![nova](../assets/new.svg) exportação de dados SaaS agora armazena em cache os atributos Entity-Attribute-Value (EAV) para a consulta de metadados do atributo.

![Correção](../assets/fix.svg) Corrigido um problema no qual o feed do `InventoryStockStatus` não era salvo na tentativa caso o produto fosse excluído.

### Versão 103.3.2

_14 de maio de 2024_

![Correção](../assets/fix.svg) Corrigido um problema no qual o campo `modifiedAt` não estava presente nos feeds de entidades removidos.

### Versão 103.3.1

_8 de maio de 2024_

![Correção](../assets/fix.svg) Corrigido um problema que fazia com que uma mensagem `Invalid Template File` fosse exibida durante a reindexação do feed de produtos quando o Page Builder estava instalado.

### Versão 103.3.0

_30 de abril de 2024_

![Novo](../assets/new.svg) tabelas de feeds de exportação imediata migradas para a estrutura unificada:
`id`, `source_entity_id`, `feed_id`, `modified_at`, `is_deleted`, `status`, `feed_data`, `feed_hash`, `errors`

![Novo](../assets/new.svg) migrou os feeds de catálogo e inventário para a solução de exportação imediata.

![Novo](../assets/new.svg) cron-jobs de feed de exportação imediata renomeados para `*_feed_resend_failed_items`.

![Novo](../assets/new.svg) renomeou feeds de exportação imediatos, IDs de exibição de indexador e tabelas de log de alterações.

- tabelas de feed (e IDs de exibição do indexador):

  - `catalog_data_exporter_products` -> `cde_products_feed`
  - `catalog_data_exporter_product_attributes` -> `cde_product_attributes_feed`
  - `catalog_data_exporter_categories` -> `cde_categories_feed`
  - `catalog_data_exporter_product_prices` -> `cde_product_prices_feed`
  - `catalog_data_exporter_product_variants` -> `cde_product_variants_feed`
  - `inventory_data_exporter_stock_status` -> `inventory_data_exporter_stock_status_feed`

- alterar nomes de tabela de log - Segue o mesmo padrão de nomenclatura das tabelas de feed, mas os nomes de tabela de log de alteração adicionam um sufixo `_cl`. Por exemplo `catalog_data_exporter_products_cl`-> `cde-products_feed_cl`

Se você tiver um código personalizado que faça referência a qualquer uma dessas entidades, atualize as referências com os novos nomes para garantir que seu código continue a funcionar corretamente.

![Correção](../assets/fix.svg) Defina o campo `modified_at` nos dados de feed somente para feeds que o exijam.

![Correção](../assets/fix.svg) Modifique a consulta `productAttributes` para recuperar apenas atributos do produto.

### Versão 103.2.6

_23 de abril de 2024_

![Correção](../assets/fix.svg) Corrigido um problema que impedia que os feeds fossem reindexados quando as tabelas tinham um prefixo.

### Versão 103.2.5

_19 de abril de 2024_

![Correção](../assets/fix.svg) Otimizou a consulta de preço.

### Versão 103.2.4

_12 de abril de 2024_

![Correção](../assets/fix.svg) Corrigido o status incorreto do Stock que era exibido para um produto quando o Commerce Inventory management estava habilitado.

### Versão 103.2.3

_3 de abril, 2024_

![Corrigir](../assets/fix.svg) preços especiais no nível do site fixo.

![Correção](../assets/fix.svg) Adicionou mutex para todos os feeds processados.

### Versão 103.2.2

_14 de março de 2024_

![Correção](../assets/fix.svg) Feeds aprimorados na estratégia de agrupamento para catálogos grandes. A tabela de lotes agora é preenchida com um número limitado de IDs para reduzir o uso da memória.

![Correção](../assets/fix.svg) Eliminou a dependência forte do CommerceInventoryDataExporter para módulos MSI.

![Corrigir](../assets/fix.svg) Logs `commerce-data-exporter` aprimorados para coletar mais informações e organizar por diferentes estágios de exportação.

### Versão 103.2.1

_5 de março de 2024_

- Versão atualizada lançada.

### Versão 103.2.0

_21 de fevereiro de 2024_

- Adição da sincronização de dados de vários threads para produtos e preços.



