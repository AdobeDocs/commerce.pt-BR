---
title: Notas de versão da Integração do AEM Assets
description: Revise as notas de versão para obter informações sobre todas as versões da Integração do AEM Assets.
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9c8173bb695ca408e0a128ab7315b837cf026fa5
workflow-type: tm+mt
source-wordcount: '2059'
ht-degree: 0%
---
# Notas de versão da Integração do AEM Assets

Essas notas de versão descrevem todas as versões da integração do AEM Assets e incluem:

![Novos](../assets/new.svg) Novos recursos
![Correção de um problema](../assets/fix.svg) Correções e melhorias
![Problema conhecido](../assets/bug.svg) Problemas conhecidos

Para alterações e correções de recursos lançadas fora da versão normal do recurso, revise as seções _Atualizações do serviço hospedado_.

Saiba mais sobre as próximas versões, o suporte ao produto e quais versões do Adobe Commerce oferecem suporte à extensão de Integração do AEM Assets, consulte os tópicos [Agendamento de versão](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/release/planning/schedule) e [Disponibilidade do produto](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/release/product-availability) do Adobe Commerce.

## Atualizações do serviço hospedado

Essas notas de versão descrevem alterações e correções de recursos que ocorreram e foram lançadas fora das versões de recursos regulares do serviço hospedado.

+++Atualizações do serviço hospedado

_11 de setembro de 2025_

![Novo problema](../assets/new.svg) Atualizou os pontos de extremidade de [correspondência automática personalizada](https://experienceleague.adobe.com/pt-br/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} com um novo atributo `asset_matches`.

_11 de fevereiro de 2025_

![Novo problema](../assets/new.svg) Agora, os comerciantes podem sincronizar imagens para produtos e categorias.

+++

## v1.4.13

_14 de dezembro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.6 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1368 -->: correção de um problema no qual a exclusão de uma imagem de [!DNL AEM Assets] não a removia de [!DNL Catalog Service] se a imagem não tivesse uma função de imagem atribuída. Essas exclusões agora são sincronizadas com [!DNL Catalog Service], de modo que a imagem não aparece mais na loja.

## v1.4.12

_28 de outubro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.6 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1335 --> Correção da manipulação de imagem da categoria ao alternar a propriedade da visualização entre o Adobe Commerce e o AEM Assets. As seleções de ativos do AEM agora são armazenadas em um atributo dedicado `asset_role_image`, preservando-as quando a propriedade é alterada. As leituras e exportações de imagem de categoria usam o valor da função de ativo do AEM quando o AEM Assets possui a visualização, incluindo valores específicos da visualização da loja durante a exportação. As URLs de entrega de ativos HTTP/HTTPS do AEM existentes na categoria `image` são migradas para o novo atributo sem substituir os valores de função de ativos existentes.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-2180 --> Corrigido o campo de categoria GraphQL `asset_role_image` para retornar `null` quando a Adobe Commerce possui a visualização e o valor de categoria de função de ativo quando a AEM Assets possui a visualização.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-2180 --> que fazia com que as funções de ativos da AEM não fossem exportadas corretamente no feed de produtos. Agora, as funções de ativos do AEM são exportadas corretamente.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1338 --> Atualizou as dependências de pacote, incluindo a restauração de requisitos explícitos para o Adobe IMS, eventos do Commerce e pacotes de ID de Serviços e a remoção do requisito explícito `magento/framework`.

## v1.4.9

_7 de outubro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue CCSAAS-5562 --> Correção de um problema intermitente em que a criação de uma categoria no Administrador exibia um erro `Deprecated Functionality` porque `null` era usado como um deslocamento de matriz. Agora, o formulário **Nova categoria** é carregado sem o aviso de substituição, e as categorias podem ser criadas com êxito.

## v1.4.8

_5 de outubro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1339 --> Correção de um problema em que imagens de categoria do AEM Assets não eram exportadas para o catálogo ou retornadas em respostas do GraphQL quando o AEM Assets era o Proprietário da visualização. Para exportar a imagem, reatribua o ativo do AEM à categoria depois de aplicar a correção.

## v1.4.7

_18 de setembro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1317 -->. Correção de um problema em que salvar a configuração **[!UICONTROL AEM Assets Integration]**, incluindo seu carregamento `workspace.json`, com o `Commerce Async Config Save` (introduzido no Adobe Commerce 2.4.7) habilitado, não era possível registrar ou atualizar o locatário com o ARES. A configuração pareceu ser salva com sucesso, mas os valores de OAuth do App Builder permaneceram inalterados. As credenciais carregadas agora são processadas corretamente pelo consumidor assíncrono.

>[!IMPORTANT]
>
>Se você usar uma correspondência personalizada com o Salvamento de Configuração Assíncrono habilitado, carregue novamente seu arquivo `workspace.json` depois da atualização. Para obter instruções, consulte [Salvar configuração assíncrona](synchronize/custom-match.md#async-config-save).

## v1.4.6

_8 de setembro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue ACAP-1272 --> As funções de imagem personalizadas do AEM agora são retidas durante a sincronização. Os valores personalizados no campo de metadados `commerce:roles` do AEM são assimilados e mapeados para dados da galeria de mídia do produto Commerce, além das quatro funções padrão (`image`, `small_image`, `thumbnail` e `swatch_image`). Para obter detalhes, consulte [Correspondência automática personalizada](synchronize/custom-match.md).

![Novo problema](../assets/new.svg)<!-- Issue ACAP-1272 --> O Adobe Commerce agora pode verificar se há atualizações da extensão de Integração do AEM Assets de forma assíncrona e notificar os administradores no Administrador quando uma nova versão estiver disponível. Os administradores também podem executar uma verificação manual usando o `bin/magento aem:assets:check-update`. Para obter detalhes, consulte [Verificar atualizações de extensão](get-started/check-for-updates.md).

## v1.4.5

_3 de agosto de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1321 --> Correção de um problema de compatibilidade com versões anteriores com visibilidade de ativos de exibição de loja. As solicitações de sincronização de ativos existentes que não especificam exibições de armazenamento ocultas continuam a funcionar sem alterações.

## v1.4.4

_30 de julho de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg) Agora, os comerciantes podem ocultar exibições de loja específicas para um ativo do AEM. Quando o AEM Assets marca uma imagem como oculta para uma ou mais visualizações da loja, o Commerce exclui essa imagem da loja nessas visualizações da loja. A galeria de mídia do produto Admin agora inclui um campo **[!UICONTROL Store View Visibility]** que mostra quais exibições de loja ocultam a imagem. <!-- Issue ACAP-1308 -->

![Correção de um problema](../assets/fix.svg) em que o pacote de integração do Page Builder exigia incorretamente o pacote `magento/module-page-builder`, impedindo que o pacote fosse instalado independentemente.

## v1.4.2

_10 de julho de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg) em que os atributos da função de ativo (imagem, imagem pequena, miniatura e imagem de amostra) podiam acumular valores vazios no nível do modo de exibição de repositório, fazendo com que as imagens parecessem ausentes nos modos de exibição de repositório não padrão. Agora, esses atributos são globais no escopo e as linhas vazias existentes na exibição de armazenamento são removidas para que as imagens herdem corretamente da exibição de armazenamento padrão. <!-- Issue ACCS-1401 -->

## v1.4.1

_15 de junho de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg) em que o cabeçalho da seção **[!UICONTROL OBSERVABILITY]** não estava presente no menu Admin **[!UICONTROL System]** quando a integração com o AEM Assets estava habilitada, deixando o link **[!UICONTROL Subscription List]** exibido sem seu cabeçalho. <!-- Issue ACAP-1302 -->

![Correção de um problema](../assets/fix.svg): correção de um problema em que salvar a configuração de integração do AEM Assets exibia um aviso de PHP bruto em vez de uma mensagem clara em instâncias nas quais a API de abertura do Dynamic Media não está habilitada. Uma mensagem de erro clara e genérica é exibida. <!-- ACAP-1298 -->

## v1.4.0

_12 de junho de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue ACAP-1101 --> Melhoria na estabilidade geral e no desempenho do processamento de eventos por meio de chamadas de atualização de ativos em lote.

## v1.3.7

_2 de junho de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue ACAP-1246 --> O administrador do Commerce inclui uma lista [!UICONTROL Sync Status] centrada em ativos para pesquisar, filtrar, classificar e revisar o AEM Assets sincronizado por atributos de ativos em vez de associações de produtos. Consulte [Exibir o status de sincronização do AEM Assets](get-started/sync-status.md){target=_blank}.

## v1.3.6

_14 de maio de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue ACAP-1268 --> Quando imagens ou ativos são importados do AEM para uma galeria de mídia do produto Commerce, o texto alternativo agora é transportado como parte da sincronização. O texto alternativo pode ser definido por exibição de loja no AEM Assets. Consulte [Texto alternativo localizado nos metadados do AEM Assets](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}.

## v1.3.5

_1º de abril de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1223 --> em que conjuntos duplicados de funções de imagens de produtos apareciam no Administrador para produtos configuráveis.

![Correção de um problema](../assets/fix.svg)<!-- Issue CCSAAS-4769 --> em `UpdateAssetImageRolesDataPatch` que causava uma violação de restrição de integridade durante atualizações ou patches de dados.

## v1.3.4

_11 de março de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue PAY-1041 --> Adição de suporte para Adobe Commerce 2.4.9-beta1 e PHP 8.5.

![Novo problema](../assets/new.svg)<!-- Issue ACCS-169 --> Os campos **[!UICONTROL Program ID]**, **[!UICONTROL Environment ID]** e [**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/pt-br/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank} agora são preenchidos automaticamente como menus suspensos com base na [sessão IMS do usuário](https://experienceleague.adobe.com/pt-br/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}.

## v1.2.14

_13 de fevereiro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACCS-171 --> Correção de um problema de [correspondência personalizada](https://experienceleague.adobe.com/pt-br/docs/commerce/aem-assets-integration/synchronize/custom-match) em que a lista suspensa de ações de tempo de execução mostrava dados de espaço de trabalho não salvos após o recarregamento da página.

## v1.2.13

_10 de fevereiro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue ACCS-171 --> Adição de um campo **[!UICONTROL Adobe I/O Workspace Configuration]** que simplifica a configuração de [correspondência personalizada](https://experienceleague.adobe.com/pt-br/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}. Os comerciantes agora podem carregar o arquivo `workspace.json` do App Builder para preencher automaticamente as credenciais do OAuth e os pontos de extremidade da ação de tempo de execução.

## v1.2.12

_29 de janeiro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1206 --> em que valores `no_selection` obsoletos em atributos personalizados para funções de ativos não eram removidos durante a sincronização de ativos, fazendo com que algumas imagens não fossem exibidas corretamente no Edge Delivery Services.

## v1.2.11

_15 de janeiro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1180 --> Melhoria na página de edição do produto ao ocultar o tamanho do arquivo e as dimensões dos ativos do AEM, pois eles são otimizados dinamicamente pela CDN. Agora, as páginas são pré-renderizadas corretamente quando a integração do AEM Assets é ativada.

## v1.2.10

_12 de janeiro de 2026_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1178 --> em que os atributos personalizados do produto não podiam ser atualizados por meio da API REST quando o produto tinha uma imagem e a integração do AEM Assets estava habilitada. Agora, os atributos personalizados do produto são atualizados corretamente por meio da API REST.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1172 --> que fazia com que imagens ocultas do produto não fossem exibidas como ocultas na interface do usuário do Administrador na página de edição do produto. Agora, o status de visibilidade da imagem é exibido corretamente.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1170 --> que fazia com que imagens de produtos da AEM Assets não fossem sincronizadas com o Adobe Commerce devido a um erro de desserialização. Agora, todos os atributos de imagem (`image`, `small_image` e `swatch_image`) são sincronizados corretamente.

## v1.2.7

_6 de novembro de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1169 --> em que as imagens em miniatura do produto eram exibidas de forma inconsistente após a habilitação da integração do AEM Assets nas páginas **Minicarrinho**, **Carrinho** e **Check-out**. Agora, as imagens do produto são renderizadas de forma consistente em todas as páginas, mesmo depois da atualização.

## v1.2.6

_24 de outubro de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1163 --> que resolvia um problema em que solicitações consecutivas de atualização de produtos em massa podiam deixar o sinalizador de rastreamento de status travado, impedindo o processamento correto de atualizações subsequentes. Agora, o status é redefinido mesmo se ocorrer um erro.

## v1.2.5

_22 de outubro de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1161 -->. Correção de um problema em que a atualização da posição de um mapeamento de imagem existente no Adobe Commerce Admin resultava em um erro de tipo PHP.

## v1.2.4

_17 de outubro de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1155 --> Melhoria na estabilidade geral dos atributos personalizados. Agora os atributos personalizados são atualizados corretamente ao usar APIs assíncronas.

![Problema corrigido](../assets/fix.svg)<!-- Issue ACAP-1074 --> Agora, a [sincronização produto-ativo](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank} não falha quando uma URL de link base é definida.

## v1.2.3

_2 de outubro de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1135 --> Corrigido um problema com a atualização dos atributos do produto. Agora os atributos do produto são atualizados conforme esperado, e um erro apropriado é retornado em vez de uma resposta 200 quando as atualizações falham.

## v1.2.2

_18 de setembro de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-1110 --> Melhoria na estabilidade geral da imagem em páginas de minicarrinho, carrinho e check-out. As imagens nessas páginas agora são carregadas corretamente.

## v1.2.0

_7 de agosto de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue ACAP-1018 --> Agora, os comerciantes podem escolher a origem dos ativos de imagem e mídia selecionando um [Proprietário da visualização](https://experienceleague.adobe.com/pt-br/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank} ao configurar a integração do Assets no Administrador.

![Novo problema](../assets/new.svg)<!-- Issue ACAP-1078 --> Atualizou os pontos de extremidade de [correspondência automática personalizada](https://experienceleague.adobe.com/pt-br/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} com um novo atributo `asset_matches`. Essa alteração permite implementar sua própria lógica de correspondência para retornar todos os ativos associados a um `productSku` específico.

## v1.1.2

_11 de junho de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue ACAP-1041 --> Adição de suporte para Adobe Commerce 2.4.8 e PHP 8.4.

## v1.1.0

_23 de abril, 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue ACAP-955 --> Agora, um [URL de Domínio Personalizado](https://experienceleague.adobe.com/pt-br/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url) pode ser usado em vez do URL de Entrega do AEM. Se um comerciante definir um **Nome de domínio personalizado** no painel do AEM, será necessário adicionar este **URL de domínio personalizado** no Commerce.

![Correção de um problema](../assets/fix.svg)<!-- Issue ACAP-987 --> Melhoria nos logs gerais dos processos de sincronização do AEM Assets.

## v1.0.22

_12 de março de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Novo problema](../assets/new.svg)<!-- Issue ACAP-xx --> Agora, a [ID do Cliente IMS do seletor do Assets](https://experienceleague.adobe.com/pt-br/docs/commerce/aem-assets-integration/get-started/setup-synchronization) é exigida pelo Seletor do Assets para habilitar o mapeamento de imagens do AEM Assets com categorias de produto e conteúdo gerado pelo Page Builder.

## v1.0.20

_11 de fevereiro de 2025_

[!BADGE Com Suporte]{type=Informative tooltip="Compatível"} no Adobe Commerce versão 2.4.5 e posteriores.

![Nova](../assets/new.svg)<!-- Issue ACAP-xx --> Versão de disponibilidade geral.
