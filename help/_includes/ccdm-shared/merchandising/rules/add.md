---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '5284'
ht-degree: 0%
---
Criar uma regra requer selecionar a exibição de catálogo à qual a regra se aplica, configurar a descrição e o tipo da regra (pesquisa, supressão de pesquisa, pesquisa padrão, categoria ou categoria padrão), definir suas condições e classificação quando aplicável, testar os resultados se uma visualização estiver disponível e publicar a regra. As regras de supressão de pesquisa não mostram uma visualização.

## Criar uma regra {#create-a-rule}

1. No menu, vá para _Merchandising_ > **Regras de merchandising**.
1. (Opcional) Select a exibição de catálogo na qual a regra se aplica usando a lista suspensa **Exibição de catálogo**.
O escopo da regra criada é o da exibição selecionada (ou de todas as exibições de catálogo se **Todas as exibições** estiver selecionado). Consulte [exibição do catálogo do Select](workspace.md#select-catalog-view) para saber como funciona o escopo da exibição do catálogo.

1. Clique em **[!UICONTROL Create rule]** para iniciar o editor de regras.

   ![Criar regra](/help/assets/ccdm-shared/rules/create-rule.png){zoomable="yes"}

### Tipos de regra

Cada tipo de regra tem um ícone de informações no editor com uma breve explicação. Use o tipo que corresponde ao local onde os compradores veem a lógica de merchandising:

| Tipo de regra | Finalidade |
| --- | --- |
| **Regra de pesquisa padrão** | Classificação e merchandising padrão para pesquisa quando nenhuma regra de pesquisa mais específica se aplica. Você só pode criar uma dessas regras; ela não pode conter condições. |
| **Regra de categoria padrão** | Aplica classificação e merchandising padrão a todas as categorias sem uma regra de categoria específica. É possível definir uma única regra de categoria padrão. Nenhum seletor de categoria ou condição de consulta de pesquisa é necessário. |
| **Regra de categoria** | Aplica merchandising e classificação às categorias selecionadas, controlando o pedido do produto nessas páginas de categoria. Tem prioridade sobre a regra de categoria padrão sem combinar as duas regras. |
| **Regra de pesquisa** | Aplica merchandising e classificação quando os compradores executam uma pesquisa que corresponde às condições de consulta da regra. |
| **Pesquisar regra de supressão** | Impede que as consultas de pesquisa correspondentes retornem produtos, de modo que a loja exibe uma página de resultados de pesquisa com zero produtos. A visibilidade do produto por meio da navegação de categoria, páginas de merchandising, recomendações e URLs diretos do produto não é afetada. |

Na seção **Criar sua regra**, você define o nome da regra, o agendamento, o tipo de regra e todas as condições e classificações aplicáveis. As regras de supressão de pesquisa bloqueiam consultas correspondentes em vez de produtos de classificação.

1. No campo **[!UICONTROL Name]**, digite um nome para a regra. Todos os nomes de regras devem ser exclusivos.
1. No campo **[!UICONTROL Description]**, insira uma descrição para a regra.
1. No campo **[!UICONTROL Date range]**, especifique a data ou o intervalo de datas em que deseja que a regra fique ativa.
1. Na seção **[!UICONTROL Rule type & conditions]**, selecione o [tipo de regra](#rule-types) que deseja usar.

>[!BEGINTABS]

>[!TAB Regra de pesquisa]

Uma regra de pesquisa aplica lógica de merchandising e classificação quando os compradores realizam uma pesquisa que corresponde às condições definidas.

As condições são os requisitos para acionar um evento. Uma regra pode ter até dez condições e 25 eventos. Uma regra padrão não pode ter condições.

![Condição de regra do Select](/help/assets/ccdm-shared/rules/rule-set-condition.png){zoomable="yes"}

**Condição única**

1. Em *Criar sua regra*, selecione a **Condição** a ser atendida e siga as instruções para concluir a instrução.

   - Pesquisar consulta contém — Digite a sequência de texto que deve estar na consulta do comprador. A configuração Corresponder determina o grau em que a consulta do comprador corresponde ao catálogo. Opções:<br /> Qualquer — Qualquer parte do texto de consulta do comprador pode corresponder à condição.<br />Todas — Todas as consultas do comprador devem corresponder à condição.
   - Pesquisar consulta é — Digite uma string de texto que corresponda exatamente à consulta do comprador. Por exemplo: &quot;calças de ioga&quot;. Regras com `Search query is` e Correspondência `All` podem ter apenas uma condição.
   - Pesquisar consulta começa com — Digite um caractere ou string de texto que deve estar no início da consulta do comprador.
   - Pesquisar consulta termina com — Digite um caractere ou string de texto que deve estar no final da consulta do comprador.

   O painel *Testar sua regra* exibe os resultados imediatamente, numerados por prioridade. Você pode usar o controle deslizante *Resultados por linha* no canto superior direito para alterar o número de produtos em cada linha.

1. Para testar outras consultas, altere o texto da consulta na caixa de pesquisa *Testar sua regra* e pressione **Retornar**.
Inicialmente, o painel de teste renderiza a consulta na caixa de pesquisa Condições. No entanto, agora ele está renderizando a consulta a partir da caixa de query de teste. O painel de teste renderiza apenas uma consulta por vez.
1. Se você gostar do resultado, atualize o texto na caixa de pesquisa *Condições*. Em seguida, clique em qualquer lugar na página para atualizar os resultados no painel de teste.
1. Opcionalmente, defina [Classificação inteligente](#intelligent-ranking), [Classificação manual](#manual-ranking) ou [Classificação de atributo](#attribute-ranking) conforme descrito nas seções a seguir. Os mesmos controles se aplicam às páginas de categoria, com todas as diferenças chamadas.

**Várias condições**

1. Para criar uma regra com várias condições, clique em **Adicionar condição**.
Uma regra pode ter até dez condições. O operador lógico que junta duas condições se baseia na configuração *Correspondência* atual. Por padrão, *Correspondência* é `All` e o operador lógico é `AND`.

1. Select a segunda condição e insira o texto de consulta necessário.

1. Para alterar a lógica da regra, altere a configuração **Corresponder** para determinar com que proximidade os critérios de pesquisa do comprador devem corresponder à condição de consulta. Defina **Correspondência** para um dos seguintes:

   - Qualquer—(Padrão) Todos os operadores lógicos na regra são definidos como `OR` e os resultados são exibidos no painel de teste.
   - Todos — Todos os operadores lógicos na regra são definidos como `AND` e os resultados são exibidos no painel de teste.

   O valor *Match* determina o operador lógico usado para unir várias condições. A alteração da configuração *Correspondência* altera todos os operadores lógicos na regra. Não é possível combinar `AND` e `OR` na mesma regra.

   Neste exemplo, em vez de procurar por &quot;calças de ioga&quot;, há duas consultas separadas que procuram por &quot;ioga&quot; ou &quot;calças&quot;. Essa regra é menos específica e é acionada com mais frequência na loja do que a outra regra.

1. Para adicionar outra condição, clique em **Adicionar condição** e repita o processo.
1. Opcionalmente, defina [Classificação inteligente](#intelligent-ranking), [Classificação manual](#manual-ranking) ou [Classificação de atributo](#attribute-ranking) conforme descrito nas seções a seguir. Os mesmos controles se aplicam às páginas de categoria, com todas as diferenças chamadas.

>[!TAB Pesquisar regra de supressão]

Uma regra de supressão de pesquisa bloqueia resultados para consultas que correspondem a suas condições. Não requer ações de classificação no nível do produto. As consultas correspondentes não retornam produtos, e a loja exibe uma página de resultados de pesquisa com zero produtos.

>[!NOTE]
>
>Não é exibida uma visualização para regras de supressão de pesquisa. Revise as condições da consulta antes de publicar e verifique as pesquisas correspondentes e não correspondentes na loja depois que a regra se tornar ativa.

1. Em **[!UICONTROL Rule type & conditions]**, selecione **Pesquisar regra de supressão**.
1. Select uma condição de consulta e insira o texto a ser correspondido:

   | Condição | Quando a consulta estiver bloqueada | Exemplo |
   | --- | --- | --- |
   | **A consulta** | A consulta inteira corresponde ao texto especificado. | `restricted item` bloqueia essa consulta exata. |
   | **Consulta contém** | A consulta inclui o texto especificado. | `restricted brand` blocos `buy restricted brand shoes`. |
   | **A consulta começa com** | A consulta começa com o texto especificado. | `restricted brand` blocos `restricted brand accessories`. |
   | **A consulta termina com** | A consulta termina com o texto especificado. | `restricted item` blocos `discount restricted item`. |

1. Conclua as [etapas de agendamento e publicação](#schedule-publish-search-suppression).

Para obter o escopo e as interações com outras regras, consulte [Pesquisar regras de supressão](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules).

>[!TAB Regra de categoria]

As regras de categoria controlam como os produtos são ordenados em **páginas de categoria**. Combine **regras de categoria** com **classificações inteligentes** e **manuais** ações para preparar descobertas, executar promoções e alinhar páginas de categoria à sua estratégia.

**Categorias de Select**

Em **Categorias**, selecione uma ou mais categorias para a regra. As categorias selecionadas aparecem abaixo do controle para que você possa confirmar o escopo. Categorias de Select de qualquer uma das seguintes maneiras:

- **Procurar na árvore de categorias**—Para carregar categorias secundárias imediatas, expanda uma categoria. Para navegar para um nível mais profundo, expanda a categoria filho. A árvore carrega um nível de cada vez.
- **Pesquisar por nome de categoria** — Insira um nome de categoria no campo **Pesquisar e selecionar categorias**. Os resultados da pesquisa incluem nomes de categoria correspondentes em todo o catálogo, incluindo categorias fora da ramificação expandida no momento. A pesquisa não corresponde ao texto do caminho da categoria.

Quando várias categorias tiverem nomes semelhantes, use o caminho de categoria exibido com cada resultado (por exemplo, `brakes/aurora`) para selecionar a categoria correta.

>[!NOTE]
>
>Expandir uma categoria carrega apenas suas categorias secundárias para navegação. Ela não seleciona a categoria ou aplica a regra às suas subcategorias. Select uma categoria para adicioná-la à regra. Para aplicar a regra às subcategorias de uma categoria, use **Aplicar às subcategorias** no menu de ação da categoria, descrito abaixo.

>[!TIP]
>
>Se uma categoria secundária não estiver visível, expanda a categoria principal para carregar o próximo nível. Se você souber o nome da categoria, use o campo de pesquisa em vez de navegar pela árvore. Esse comportamento é útil para catálogos grandes, já que os níveis de categoria são carregados sob demanda.

1. Na lista de categorias selecionadas, clique nos três pontos ao lado de uma categoria e selecione para:

   - **Excluir** — Remove a categoria da regra.
   - **Aplicar às subcategorias** — Aplica a regra às subcategorias que ainda não têm uma regra de merchandising ativa definida.
   - **Visualizar** — Mostra como a página de categoria aparece em sua vitrine.

1. Opcionalmente, defina [Classificação inteligente](#intelligent-ranking), [Classificação manual](#manual-ranking) ou [Classificação de atributo](#attribute-ranking) conforme descrito nas seções a seguir. Os mesmos controles se aplicam às regras de pesquisa, com todas as diferenças chamadas.

   ![Menu de Ação da Categoria](/help/assets/ccdm-shared/rules/category-action-menu.png){zoomable="yes"}

>[!TAB Regra de categoria padrão]

Uma regra de categoria padrão fornece lógica de classificação e merchandising para todas as categorias sem uma regra de categoria específica. Ao contrário de uma regra específica de categoria, ela não exibe um seletor de categoria. Não é necessário selecionar uma categoria raiz ou aplicar a regra a subcategorias.

Em **[!UICONTROL Rule type & conditions]**, selecione **Regra de categoria padrão** e configure a classificação e a lógica de merchandising. Siga [Criar e gerenciar uma regra de categoria padrão](#default-category-rule) para publicar e verificar a regra.

Somente uma regra se aplica por categoria. Uma regra de categoria explícita substitui a regra de categoria padrão para essa categoria; suas ações não são empilhadas com as ações da regra padrão.

>[!ENDTABS]

### Criar e gerenciar uma regra de categoria padrão {#default-category-rule}

Use uma única **Regra de categoria padrão** para estabelecer uma estratégia de merchandising compartilhada sem manter uma regra para cada categoria. A dica de ferramenta de informações do tipo de regra diz: &quot;Aplica uma classificação padrão global e uma lógica de merchandising a todas as categorias quando nenhuma regra de categoria mais específica é correspondida&quot;.

1. Abra **Merchandising** > **Regras de merchandising**.
1. **Todas as exibições** do Select ou a **Exibição de catálogo** específica à qual a regra se aplica.
1. Clique em **[!UICONTROL Create rule]**.
1. Insira um **Nome** exclusivo e uma **Descrição** que identifique a regra como o padrão da categoria.
1. Em **[!UICONTROL Rule type & conditions]**, selecione **Regra de categoria padrão**.

   Nenhum seletor de categoria é exibido. A regra cobre automaticamente categorias sem uma regra de categoria específica; não é necessária nenhuma seleção ou exportação de categoria raiz.

1. Configure a lógica de classificação e merchandising, como uma estratégia de [classificação inteligente](#intelligent-ranking) ou ações de [classificação manual](#manual-ranking) para impulsionar produtos entre categorias.
1. Defina o **Intervalo de datas**, revise a configuração e clique em **Salvar e publicar**.
1. Depois que a regra se tornar ativa, verifique uma categoria sem uma regra explícita e uma categoria com sua própria regra na loja. O primeiro usa a regra de categoria padrão, o segundo usa somente a regra específica da categoria. Aguarde até 15 minutos para que os resultados em cache sejam atualizados.

Por exemplo, use a regra de categoria padrão para classificar os produtos por **Mais visualizados**, enquanto uma categoria sazonal usa sua própria regra para promover produtos de campanha. A categoria sazonal não recebe também a classificação da regra padrão ou as ações de merchandising.

Para atualizar a regra de categoria padrão, localize-a no espaço de trabalho e selecione **Mais** (...) > **Editar**. Altere sua classificação, ações de merchandising ou detalhes e clique em **Salvar e publicar**. Edite o padrão existente em vez de criar outro. As regras específicas de categoria existentes e seu comportamento não são afetados.

### Criar e gerenciar regras de supressão de pesquisa {#search-suppression-rules}

Use este fluxo de trabalho para bloquear termos de pesquisa sem alterar a visibilidade do produto em outro lugar na loja.

1. Abra **Merchandising** > **Regras de merchandising**.
1. **Todas as exibições** do Select ou a **Exibição de catálogo** específica onde a restrição é necessária.
1. Clique em **[!UICONTROL Create rule]**.
1. Insira um **Nome** exclusivo e uma **Descrição** que explique a restrição.
1. Em **[!UICONTROL Rule type & conditions]**, selecione **Pesquisar regra de supressão**.
1. Configurar **Consulta**, **Consulta contém**, **Consulta começa com** ou **Consulta termina com**, conforme descrito na guia **Regra de supressão de pesquisa** acima.
1. Conclua as [etapas de agendamento e publicação](#schedule-publish-search-suppression).

#### Agendar e publicar uma regra de supressão de pesquisa {#schedule-publish-search-suppression}

1. Em **[!UICONTROL Date range]**, defina a data de início e, se necessário, a data de término da restrição. Use uma data inicial futura para programar a regra.
1. Revise as condições da consulta.
1. Clique em **Salvar e publicar**.
1. Localize a regra no espaço de trabalho *Regras de merchandising* e confirme seu status e datas. Uma regra programada entra em vigor durante seu intervalo de datas configurado quando ativada.
1. Depois que a regra se tornar ativa, confirme se uma pesquisa de vitrine correspondente exibe uma página de resultados de pesquisa com zero produtos. Os resultados da consulta em cache podem levar até 15 minutos para serem atualizados.

#### Editar uma regra de supressão de pesquisa

1. No espaço de trabalho *Regras de Merchandising*, localize a regra e abra **Mais** (...) > **Editar**.
1. Atualize suas condições de consulta, nome, descrição ou intervalo de datas, conforme necessário.
1. Revise as condições de consulta atualizadas.
1. Clique em **Salvar e publicar** para publicar as alterações.
1. Depois que a regra atualizada se tornar ativa, verifique as pesquisas correspondentes e não correspondentes na loja. Os resultados da consulta em cache podem levar até 15 minutos para serem atualizados.

O escopo de exibição do catálogo não pode ser alterado após a criação. Para aplicar a restrição a outro escopo, crie uma regra nessa exibição de catálogo.

#### Ativar ou desativar uma regra de supressão de pesquisa

1. No espaço de trabalho *Regras de merchandising*, localize a regra e abra **Mais** (...) menu.
1. Select **Desabilitar Regra** para interromper a aplicação da restrição de pesquisa ou **Habilitar Regra** para aplicá-la de acordo com suas datas configuradas.
1. Confirme o status da regra no espaço de trabalho.

A desativação de uma regra preserva sua configuração. Para alterar suas condições ou agendamento, edite e publique a regra. Consulte [Workspace de regras de merchandising](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/merchandising/rules/workspace) para obter detalhes.

### Classificação inteligente {#intelligent-ranking}

A classificação inteligente solicita produtos usando **sinais comportamentais** e, quando aplicável, IA. Aplica-se a **regras de pesquisa**, **regras de pesquisa padrão**, **regras de categoria** e a **regra de categoria padrão** (páginas de categoria). Para **pesquisas** do comprador, a classificação também pesa **relevância textual** para a consulta; as **páginas de categoria** não usam o texto da consulta da mesma maneira; o editor focaliza estratégias comportamentais.

Os proprietários de lojas podem definir estratégias como as seguintes. Os rótulos exatos e as janelas de tempo correspondem ao editor de regras e diferem um pouco de acordo com o tipo de regra.

![Classificações inteligentes](/help/assets/ccdm-shared/rules/rule-intelligent-ranking.png){zoomable="yes"}

- **Mais comprados** / **Mais comprados**—Classifica por frequência de compra por SKU em uma janela recente (por exemplo, os 7 dias anteriores para contextos de pesquisa).
- **Mais adicionados ao carrinho** — Classifica por atividade total de adição ao carrinho em uma janela recente (por exemplo, os 7 dias anteriores para contextos de pesquisa).
- **Mais visualizados** — Classificações por exibições por SKU em uma janela recente (por exemplo, os 7 dias anteriores para contextos de pesquisa).
- **Recomendado para você** — Usa o sinal `viewed-viewed`: os compradores que visualizaram este SKU também visualizaram outros SKUs; oferece suporte à ordenação personalizada em páginas de categoria, quando disponíveis.
- **Tendências** — Enfatiza a popularidade recente (para pesquisa, exibições de página nas últimas 72 horas para eventos em segundo plano e 24 horas para eventos em primeiro plano).
- **Nenhum** — Para pesquisa e listagens padrão, os produtos são ordenados por **Relevância**. Para **regras de categoria**, o usa a ordem de merchandising padrão para a categoria quando você não escolhe outra estratégia inteligente.

Select a estratégia para sua regra. O painel **[!UICONTROL Test your rule]** mostra os resultados esperados para regras orientadas por pesquisa; **regras de categoria** use a visualização de categoria.

#### Sinais comportamentais para produtos e variantes configuráveis {#behavioral-signals-variants}

A classificação inteligente coleta sinais comportamentais em relação ao produto específico com o qual um comprador interage. Para um produto configurável, isso significa que os sinais são gravados no nível da **variante** (produto simples), não contra o pai configurável.

Ao classificar um produto configurável, a classificação inteligente agrega os sinais comportamentais coletados de todas as suas variantes e os enrola até o pai configurável. A pontuação de classificação de um produto configurável reflete os sinais combinados de cada variante.

Essa agregação ocorre no escopo da categoria que está sendo pesquisada. Uma variante contribui apenas com seus sinais comportamentais para a pontuação de classificação do pai configurável para categorias às quais a **variante** está atribuída. Se uma variante estiver ausente em uma categoria, seus sinais não contarão para a classificação do pai nessa categoria, mesmo quando o pai configurável estiver atribuído lá.

**Prática recomendada:** revisar atribuições de categoria para todas as variantes de produtos. Confirme se todas as variantes estão atribuídas a cada categoria em que influenciam a classificação.

**Exemplo:**

Um comerciante organiza um catálogo em subcategorias específicas de tamanho, como **200g** e **500g**. Um produto configurável tem duas variantes, uma para cada tamanho. Se somente a variante 200g for atribuída à categoria 200g, as compras e as exibições da variante 500g não contribuirão para a pontuação de classificação do produto configurável nessa página. Esse comportamento é verdadeiro mesmo se a variante 500g vender bem em outros lugares. O produto configurável poderá então ser classificado abaixo do esperado ou inconsistente com o desempenho real das vendas na página de categoria 200g. Atribuir ambas as variantes às respectivas categorias resolve a incompatibilidade.

#### Aumento inteligente de classificação {#intelligent-ranking-boost}

Para **Recomendado para você**, **Mais visualizados**, **Mais comprados**, **Mais adicionados ao carrinho** e **Tendências**, o editor mostra **[!UICONTROL Intelligent Ranking Boost]** (o fator de reforço). Ela não é usada quando você seleciona **Nenhum**.

Use este controle para equilibrar como **sinais comportamentais** influenciam a ordenação em relação à **relevância textual** na pesquisa e em relação a outros sinais de classificação em **páginas de categoria** e **listagens padrão**. O reforço está disponível para **regras de pesquisa**, **regras para todos os produtos** e **regras de categoria**; cada regra armazena seu próprio valor.

| Comportamento | Detalhe |
| --- | --- |
| Padrão | `50`. |
| Intervalo | De `1` (influência comportamental mais delicada) até `1000` (influência mais forte). |
| Escopo | Aplica-se somente a consultas ou listagens direcionadas pela regra. Outras regras mantêm seus próprios valores de reforço. |
| Visualização | A pré-visualização da regra usa o mesmo reforço que os resultados em tempo real dessa regra. |
| Indexação | Aplicado em **tempo de consulta**; você não precisa de uma ressincronização de catálogo ou reindexação completa apenas porque você alterou esta configuração. |

**Quando aumentar ou diminuir o aumento**

- **Aumente** o aumento quando estratégias como **Mais visualizadas** devem exibir SKUs de alto engajamento de forma mais agressiva para consultas ambíguas ou amplas, sem fixar manualmente cada slot.
- **Diminua** o aumento quando quiser que a qualidade da correspondência textual direcione a lista com mais rigor e que os dados comportamentais mudem apenas ligeiramente a ordem.

**Quando usar a classificação manual**

Use o **pin**, o **boost** ou o **bury** para colocar produtos em posições exatas ou garantir a visibilidade, independentemente dos sinais de todo o catálogo. **[!UICONTROL Intelligent Ranking Boost]** ajusta o peso comportamental **global** dessa regra, mas não substitui o controle no nível de SKU.

>[!NOTE]
>
> Um **[!UICONTROL Intelligent Ranking Boost]** alto pode compensar um **aumento manual** no mesmo produto. Se uma SKU aumentada estiver em uma posição inferior à que você espera na visualização da regra ou na vitrine, **[!UICONTROL Intelligent Ranking Boost]** ou **fixe** o produto para uma posição específica. Qualquer uma dessas alterações coloca o produto classificado manualmente no topo da lista.

#### Como funciona a pontuação inteligente de classificação (pesquisa)

Para **resultados de pesquisa** (e a consulta de teste no editor de regras), a classificação inteligente determina a ordem final do produto ao combinar dois fatores principais: **relevância textual** e **sinais comportamentais**. Entender como esses fatores interagem ajuda a definir expectativas realistas para os resultados da pesquisa.

**Componentes de pontuação:**

- **Relevância textual**: o fator dominante na pontuação. Isso mede o nível de correspondência entre o nome, a descrição e os atributos de um produto e a consulta de pesquisa. A pontuação de relevância do texto é ilimitada (não tem limite superior específico) e fatores como esses a influenciam:

  - Frequência de ocorrência de palavras correspondentes.
  - Comprimento (por palavras) dos nomes/descrições dos produtos.

- **Sinais comportamentais**: um aumento limitado aplicado sobre a pontuação de relevância do texto. Ao selecionar uma estratégia de classificação inteligente como &quot;Mais visualizados&quot; ou &quot;Mais comprados&quot;, os produtos com sinais comportamentais mais altos recebem um peso relativo maior. A força desse peso é controlada por **[!UICONTROL Intelligent Ranking Boost]** (consulte [Aumento inteligente de classificação](#intelligent-ranking-boost)). O reforço permanece limitado, mas você pode aumentar o quanto ele altera a ordem.

**Por que o produto mais exibido pode não aparecer primeiro:**

A relevância textual muitas vezes domina a classificação porque sua pontuação é ilimitada, enquanto o modelo de impulso limita a influência comportamental. Os produtos com correspondência de texto muito forte ainda podem superar as SKUs com maior engajamento, a menos que você gere **[!UICONTROL Intelligent Ranking Boost]** para essa regra. Mesmo em valores de reforço mais altos, uma lacuna de relevância de texto extrema pode não inverter totalmente a lista; a qualidade da correspondência de texto permanece um fator determinante principal. Sempre confirmar no **[!UICONTROL Test your rule]** as consultas importantes para você.

**Exemplo:**

Um comerciante usa a estratégia de classificação inteligente &quot;Mais visualizada&quot; e pesquisa por **vela**. Eles esperam que o SKU YAN-K-E-512 do produto apareça no topo dos resultados porque ele tem a maior contagem de visualizações. No entanto, outros produtos têm classificação mais alta:

- **Vela do Texas** (1ª posição): tem um nome de produto mais curto e limpo que cria uma alta pontuação de relevância de texto. Mesmo tendo menos visualizações que **YAN-K-E-512**, sua correspondência de texto superior supera o aumento comportamental.

- **YAN-K-E-512** (posição inferior): apesar de ter o maior percentil de exibição nos dados comportamentais &quot;Mais visualizados&quot;, seu nome complexo baseado em SKU gera uma pontuação de relevância de texto mais baixa. No **[!UICONTROL Intelligent Ranking Boost]** (`50`) padrão, a influência comportamental pode não ser suficiente para superar essa lacuna de texto. O aumento pode aumentar o **YAN-K-E-512** entre os produtos que já correspondem à consulta. O **YAN-K-E-512** também deve corresponder à consulta: pelo menos um atributo pesquisável para esse SKU deve incluir **vela**, ou ele não aparece nos resultados e o reforço não pode ser aplicado.

**Exemplo (consulta ampla):**

Para uma consulta como **wood**, vários produtos podem compartilhar relevância textual semelhante, enquanto as contagens de exibições são diferentes. Com a opção **Mais visualizadas** selecionada, o aumento de **[!UICONTROL Intelligent Ranking Boost]** torna a SKU relevante mais visualizada historicamente mais provável de aparecer acima de correspondências mais claras. Diminuir o aumento mantém os resultados mais próximos da ordem textual pura.

Para melhorar a localização de produtos usando regras, consulte [regras de pesquisa](best-practice.md#tips-to-optimize-search-rules).

#### Avisos

- Apóstrofos e citações em queries podem levar a alguns problemas menores com classificação e relevância em alguns idiomas.
- Se os resultados de classificação inteligentes não estiverem correlacionados com as vendas reais ou com o desempenho da exibição, confirme se todas as variantes de produto relevantes estão atribuídas à categoria que está sendo analisada. As atribuições de categoria de variante ausentes são uma causa comum e facilmente ignorada do comportamento inesperado da classificação. Consulte [Sinais comportamentais para produtos e variantes configuráveis](#behavioral-signals-variants).
- Para garantir que a classificação inteligente funcione corretamente para **pesquisa**, verifique se o **Peso de Pesquisa** para qualquer atributo usado para pesquisa ou filtragem (facetas) é `5` ou menos. (Esta orientação se aplica à indexação de pesquisa, não a fluxos de merchandising somente de categoria.)

Para obter informações sobre a configuração de pesos de pesquisa:

- Para todas as implantações do Adobe Commerce, consulte [Resultados da Pesquisa](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/catalog/catalog/search/search-results) no _Guia de Gerenciamento de Catálogo_.
- Para implantações independentes do Adobe Commerce Optimizer, consulte a [API REST de metadados](https://developer.adobe.com/commerce/services/reference/rest/#operation/createProductMetadata) no _Guia do Desenvolvedor de Serviços de Merchandising_.

### Classificação manual {#manual-ranking}

Os eventos de **Classificação manual** ajustam o pedido de produtos para **resultados de pesquisa** (quando as condições da sua regra são atendidas), para **listas de produtos padrão** e para as listas da **página de categoria**. Uma única regra pode ter até 25 eventos.

- **[!UICONTROL Boost]** — Move um SKU para cima na lista.
- **[!UICONTROL Bury]** — Move um SKU para baixo na lista.
- **[!UICONTROL Pin a product]** — Corrige um SKU na posição selecionada na lista.
- **[!UICONTROL Hide a product]** — Exclui um SKU dos resultados (orientado para pesquisa; confirmar comportamento para regras de categoria no editor).

A maneira mais fácil de fixar um produto é arrastando e soltando.

1. Clique e arraste um produto no Painel de teste. Arraste e solte-o na posição desejada. Os campos Produto e Posição são automaticamente preenchidos no painel Eventos.

   Clique no ícone de pino para fixar um produto no local atual. Use o menu de contexto de reticências para &quot;Fixar na parte superior&quot; ou &quot;Fixar na parte inferior&quot;.

>[!NOTE]
>
>**Regras de pesquisa**—Você só pode fixar produtos que aparecem nos resultados da pesquisa para as condições de consulta e regra configuradas. Os produtos devem ser indexados, visíveis, em estoque e atender a todos os filtros de regra para terem direito a fixação. Se um produto não aparecer na visualização ou nos resultados da regra, a fixação não terá efeito.
>
>**Classificação padrão** — As posições manuais se aplicam quando o comprador usa a classificação padrão: **Classificar por: Mais Relevante** para pesquisa ou **relevância** / **posição** para listagens de categoria. Se o comprador mudar de classificação, por exemplo, por nome, o comportamento fixado, impulsionado, enterrado ou oculto talvez não corresponda mais à visualização.

Ou eventos podem ser definidos manualmente:

1. Em *Eventos*, escolha o **Evento** que ocorrerá quando as condições associadas forem atendidas.

   Por exemplo, escolha **[!UICONTROL Hide a product]**. Em seguida, insira a frase que corresponde a parte ou ao nome completo ou SKU do produto que deseja ocultar.

1. Para vários eventos, escolha outros eventos que deseja acionar quando as condições forem atendidas.

Quando **[!UICONTROL Hide a product]** é configurado na **regra de pesquisa padrão**, os produtos excluídos também são removidos das **sugestões de pesquisa e preenchimento automático**. Para bloquear uma consulta inteira em vez de produtos selecionados, use uma [regra de supressão de pesquisa](#search-suppression-rules).

### Classificação de atributo {#attribute-ranking}

>[!AVAILABILITY]
>
>Este recurso está em [beta](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/release/beta#attribute-ranking-public-beta).

**A classificação de atributo** aplica automaticamente uma ação **[!UICONTROL Boost]**, **[!UICONTROL Bury]** ou **[!UICONTROL Hide]** a cada produto que corresponde a uma ou mais condições de atributo, sem exigir que você selecione SKUs individuais. A classificação de atributos aparece no editor de regras junto com a [Classificação inteligente](#intelligent-ranking) e a [Classificação manual](#manual-ranking), e está disponível para a **Regra de todos os produtos**, **Regras de pesquisa** e **Regras de categoria**. Use-o para dimensionar o merchandising em grandes catálogos, por exemplo, aumentando cada produto de uma determinada marca ou enterrando cada produto em uma cor descontinuada.

![Classificação de atributo](/help/assets/ccdm-shared/rules/attribute-rank-rule.png){zoomable="yes"}

1. No editor de regras, expanda **[!UICONTROL Attribute ranking]**.
1. Clique em **[!UICONTROL Add attribute]** para adicionar uma condição de atributo.
1. Na lista suspensa na parte superior da condição, selecione a ação a ser aplicada aos produtos correspondentes: **[!UICONTROL Boost]**, **[!UICONTROL Bury]** ou **[!UICONTROL Hide]**.
1. Em **[!UICONTROL Attribute]**, selecione o atributo de produto a ser correspondido, como **Marca**, **Categoria**, **País**, **Fabricante** ou **Modelo**. Somente atributos filtráveis e baseados em texto estão disponíveis.
1. Em **[!UICONTROL Value]**, digite um valor e pressione **Return** para adicioná-lo. Para adicionar mais valores, repita o processo. Cada valor aparece como uma marca removível em **[!UICONTROL Selected values]**. Um produto corresponde à condição se tiver qualquer um dos valores listados.

   >[!NOTE]
   >
   >O campo **[!UICONTROL Value]** aceita texto livre e diferencia maiúsculas de minúsculas. Depois de adicionar um valor, verifique o painel de teste para confirmar se ele corresponde aos produtos esperados.

1. Para definir com que intensidade a ação move produtos correspondentes, arraste o controle deslizante **[!UICONTROL Boost strength]** para **[!UICONTROL Boost]** e **[!UICONTROL Bury]**.
1. Para adicionar outra condição, clique em **[!UICONTROL Add attribute]** e repita as etapas anteriores.

A fixação não está disponível na classificação de atributos, pois atribui um produto a uma posição exata, enquanto uma condição de atributo pode corresponder a muitos produtos de uma só vez. Para fixar um produto específico, use a [Classificação manual](#manual-ranking) diretamente na SKU.

As condições de classificação de atributo também são chamadas de **Eventos de merchandising baseados em atributo**. Os produtos excluídos por uma ação **[!UICONTROL Hide]** na **regra de pesquisa padrão** também são excluídos das **sugestões de pesquisa e do preenchimento automático**, da mesma forma que as exclusões manuais nessa regra. Essas exclusões de nível de produto diferem de [supressão de pesquisa](#search-suppression-rules), que bloqueia todos os resultados para uma consulta correspondente.

#### Como a classificação de atributos interage com a classificação inteligente

Quando uma regra combina uma estratégia de classificação inteligente com uma ou mais condições de atributo, a ação de atributo tem prioridade para qualquer produto correspondente. A classificação inteligente continua a solicitar os produtos restantes e incomparáveis.

#### Quando as condições do atributo entram em conflito entre si

Um único produto pode corresponder a mais de uma condição de atributo, seja na mesma regra ou em regras diferentes. Quando as condições de correspondência especificam ações conflitantes para o mesmo produto, **[!UICONTROL Hide]** tem prioridade sobre **[!UICONTROL Boost]** e **[!UICONTROL Bury]**.

Por exemplo, uma condição melhora todos os produtos com `season = Christmas` e outra oculta todos os produtos com `brand = Nike`. Um produto com `season = Christmas` e `brand = Nike` está oculto, porque **[!UICONTROL Hide]** tem prioridade sobre **[!UICONTROL Boost]**.

#### Limites

Uma única regra pode ter até 25 condições de atributo, o mesmo limite que os eventos de classificação manuais.

### Finalização da regra {#finalizing-the-rule}

Para regras de supressão de pesquisa, siga [Agendar e publicar uma regra de supressão de pesquisa](#schedule-publish-search-suppression). Essas regras não mostram uma visualização.

Para a regra de categoria padrão, siga [Criar e gerenciar uma regra de categoria padrão](#default-category-rule), incluindo a verificação em páginas de categoria com e sem uma regra específica.

1. Examine os resultados da regra no painel de teste.
1. Se a regra tiver várias consultas, teste cada uma que possa ser afetada pela regra.
1. Ao concluir, clique em **Salvar e publicar**.

   A regra é adicionada à lista no espaço de trabalho *Regras*.

1. Embora as regras ativas entrem em vigor imediatamente, talvez seja necessário aguardar até 15 minutos para que os resultados da consulta em cache na loja sejam atualizados.

>[!NOTE]
>
>As regras de classificação e os produtos classificados manualmente são aplicados aos resultados da **pesquisa** quando a ordem de classificação padrão, &quot;Classificar por: Mais Relevante&quot;, é selecionada. Se um comprador alterar a ordem de classificação para algo como classificar por nome, as regras de classificação e as classificações manuais não estarão mais em vigor. Esse comportamento de classificação não permite que uma consulta bloqueada ignore a supressão de pesquisa. Para as listagens de **categoria**, o comportamento de classificação padrão é descrito em [Classificação manual](#manual-ranking).

## Editar, exibir e excluir regras {#edit-view-and-delete-rules}

Para atualizar as propriedades das regras existentes, siga estas instruções. Não é possível alterar a exibição de catálogo (escopo) de uma regra após sua criação; o escopo é definido quando você cria a regra. Consulte [exibição do catálogo do Select](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/merchandising/rules/workspace#select-catalog-view).

### Editar regra

1. No espaço de trabalho *Regras de merchandising*, encontre a regra na grade que você deseja editar e clique em **Mais** (...) opções.
1. Clique em **Editar** para acessar o editor de regras.
1. Atualize as condições, os operadores e os eventos, conforme aplicável ao tipo de regra. As regras de supressão de pesquisa usam condições de consulta em vez de eventos de classificação.
1. Atualize os campos nome, data inicial e final e descrição, conforme necessário. Todos os nomes de regras devem ser exclusivos.
1. Teste a regra se uma visualização estiver disponível. Para regras de supressão de pesquisa, revise as condições de consulta e verifique as pesquisas de vitrine depois que a regra atualizada se tornar ativa.
1. Publique as alterações.
A regra é adicionada à lista no espaço de trabalho *Regras*. Embora as regras ativas entrem em vigor imediatamente, pode levar até 15 minutos para que os resultados da consulta em cache na loja sejam atualizados.

### Exibir detalhes

Esta opção fornece uma maneira rápida de ver todos os parâmetros de regra, enquanto permanece na tabela *Regras*.

1. No espaço de trabalho *Regras de merchandising*, encontre a regra na grade que você deseja editar e clique em **Mais** (...) opções.
1. Clique em **Exibir detalhes** para exibir os parâmetros da regra.
1. Escolha **Editar** ou **Excluir** ou clique no X para fechar o painel.

### Excluir regra

1. No espaço de trabalho *Regras*, localize a regra na grade que você deseja editar e clique em **Mais** (...) opções.
1. Clique em **Excluir**.

## Descrições dos campos {#field-descriptions}

### Condições (if)

| Condição | Descrição |
| --- | --- |
| A consulta de pesquisa contém | Um caractere ou sequência de texto incluída na consulta do comprador. A consulta do comprador precisa corresponder apenas a um único caractere para atender a essa condição. |
| A consulta de pesquisa é | Um caractere ou sequência de texto que corresponde exatamente à consulta do comprador. Consultas complexas com várias condições não podem ser compostas quando essa condição é usada. |
| A consulta de pesquisa começa com | A consulta do comprador começa com esse caractere ou sequência de texto. |
| A consulta de pesquisa termina com | A consulta do comprador termina com esse caractere ou sequência de texto. |

### Operadores lógicos

| Operador | Descrição |
| --- | --- |
| OU | (Padrão) O operador lógico `OR` compara duas condições e atende aos requisitos para acionar um evento se pelo menos uma condição for verdadeira. |
| E | O operador lógico `AND` compara duas condições e atende aos requisitos para acionar um evento se ambas as condições forem verdadeiras. |

### Corresponder operadores

| Operador | Descrição |
| --- | --- |
| Qualquer | Altera todos os operadores lógicos na regra para `OR` e retorna o conjunto de produtos correspondentes. |
| Todos | Altera todos os operadores lógicos na regra para `AND` e retorna o conjunto de produtos correspondentes. |

### Eventos de classificação manual

| Evento | Descrição |
| --- | --- |
| [!UICONTROL Boost] | Move um SKU ou intervalo de SKUs para cima na lista (pesquisa ou categoria). Cada uma é marcada com um selo de visualização &quot;impulsionado&quot; nos resultados do teste. |
| [!UICONTROL Bury] | Move um SKU ou intervalo de SKUs para baixo na lista. Cada uma está marcada com um selo de visualização &quot;enterrado&quot; nos resultados do teste. |
| [!UICONTROL Pin a product] | Anexa um único SKU a uma posição específica na lista. O produto é marcado com um selo de visualização &quot;fixado&quot; nos resultados do teste. |
| [!UICONTROL Hide a product] | Exclui um SKU, ou intervalo de SKUs, dos resultados (orientado para pesquisa; confirme as regras de categoria no editor). |

### Condições de classificação de atributo

| Campo | Descrição |
| --- | --- |
| Ação | A ação aplicada a cada produto que corresponde à condição: **[!UICONTROL Boost]**, **[!UICONTROL Bury]** ou **[!UICONTROL Hide]**. |
| [!UICONTROL Attribute] | O atributo de produto filtrável baseado em texto para os destinos de condição, como **Marca**, **Categoria**, **País**, **Fabricante** ou **Modelo**. |
| [!UICONTROL Value] | Um ou mais valores de atributo que um produto deve ter para corresponder à condição. Digite um valor e pressione Return para adicioná-lo como uma tag; um produto é correspondente se tiver qualquer um dos valores listados. |
| [!UICONTROL Boost strength] | Para **[!UICONTROL Boost]** e **[!UICONTROL Bury]**, um controle deslizante que controla com que intensidade a ação move os produtos correspondentes. Mostrado somente para **[!UICONTROL Boost]** e **[!UICONTROL Bury]**, não **[!UICONTROL Hide]**. |

### Controles inteligentes de classificação

| Campo | Descrição |
| --- | --- |
| [!UICONTROL Intelligent Ranking Boost] | Quando uma estratégia inteligente diferente de **Nenhuma** é selecionada, esta configuração controla com que intensidade os sinais comportamentais influenciam a classificação dessa regra. Padrão `50`; intervalo permitido `1`-`1000`. Aplicado no momento da consulta; a visualização da regra corresponde ao comportamento em tempo real da regra configurada. |

### Detalhes

| Campo | Descrição |
| --- | --- |
| Nome | O nome da regra. Rule names must be unique. |
| Tipo de regra | **Regra de pesquisa padrão**, **Regra de categoria padrão** (categorias sem uma regra específica), **Regra de pesquisa** (condições de pesquisa específicas), **Regra de supressão de pesquisa** (blocos que correspondem a consultas) ou **Regra de categoria** (páginas de categoria selecionadas), selecionadas em **Tipo de regra e condições**. |
| Data inicial | A data de início da regra, se programada. |
| Data final | A data final da regra, se programada. |
| Descrição | Uma breve descrição da regra. |
