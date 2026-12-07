---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '1388'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.pt-BR/blob/main/help/_includes/ccdm-shared/merchandising/rules/workspace.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Workspace de regras de merchandising

O espaço de trabalho *Regras de merchandising* lista a seleção atual de regras e seus status, e fornece acesso às ferramentas necessárias para criar e gerenciar regras. Você pode aplicar regras de escopo a todas as [exibições de catálogo](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/setup/catalog-view) (globais) ou a uma única exibição de catálogo. Consulte [exibição de catálogo do Select](#select-catalog-view) para saber como filtrar por exibição de catálogo e criar regras por exibição de catálogo. No espaço de trabalho, é possível:

- Pesquisar regras
- Exibir detalhes da regra
- Ativar/desativar regras
- Excluir regras
- Acessar o editor de regras

O espaço de trabalho também inclui **[regras de supressão de pesquisa](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules)**. Use os mesmos controles de gerenciamento de regras para editar, agendar, ativar ou desativar essas regras. Para configurar condições de consulta e publicar alterações, consulte [Criar e gerenciar regras de supressão de pesquisa](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/merchandising/rules/add#search-suppression-rules). Não é exibida uma visualização para regras de supressão de pesquisa.

![Workspace de regras de merchandising](/help/assets/ccdm-shared/rules/rules-workspace.png)

## Gerenciar a regra de categoria padrão {#default-category-rule}

A **Regra de categoria padrão** é um tipo de regra separado da **Regra de categoria** e da **Regra de pesquisa padrão**. Ela fornece lógica de classificação e merchandising para todas as categorias sem uma regra de categoria específica. É possível definir uma única regra de categoria padrão; não é necessário selecionar categorias ou uma categoria raiz do Adobe Commerce.

No espaço de trabalho, procure por **Categoria padrão** na coluna **Condições** para identificar a regra de categoria padrão. Regras específicas de categoria exibem **Categoria**, enquanto a regra de pesquisa padrão exibe **Padrão**.

1. Para criar a regra, clique em **[!UICONTROL Create rule]** e selecione **Regra de categoria padrão** em **[!UICONTROL Rule type & conditions]**. Siga [Criar e gerenciar uma regra de categoria padrão](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/merchandising/rules/add#default-category-rule).
1. Para atualizar o padrão existente, encontre a linha marcada **Categoria padrão** e selecione **Mais** (...) > **Editar**. Revise sua classificação, ações de merchandising e detalhes, e clique em **Salvar e publicar**.
1. Após a publicação, verifique as páginas de categoria sem uma regra específica para verificar o comportamento padrão. Verifique também uma categoria com sua própria regra para confirmar se o merchandising existente permanece inalterado.

Uma regra específica de categoria tem prioridade sobre a regra de categoria padrão. Somente uma regra se aplica a cada categoria; as regras não são empilhadas. Para conhecer o comportamento de fallback, consulte [Regra de categoria padrão](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/merchandising/rules/overview#default-category-rule).

## Mostrar/ocultar colunas

1. No canto superior direito, clique em **Mostrar/ocultar** ![Seletor de coluna](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png) colunas.

1. No menu, siga um destes procedimentos:

   - Para mostrar uma coluna oculta, clique em qualquer nome de coluna sem uma marca de seleção.
   - Para ocultar uma coluna visível, clique em qualquer nome de coluna com uma marca de seleção.

## Filtrar regras por status

1. Se o armazenamento tiver muitas regras, você poderá filtrar as regras por status para reduzir a lista. Por padrão, a lista Regras exibe todas as regras.

1. Para listar apenas as regras com uma configuração de status específica, defina **Status** como um dos seguintes:

   - Todos
   - Ativo
   - Inativo
   - Agendado
   - Rascunho

   Você também pode filtrar por **Condições**, **Data de início**, **Data de término** e **Última atualização**.

## Exibir detalhes

O painel de detalhes mostra o nome da regra, o status, as condições e os eventos, as datas de início e término, a descrição e a data da última edição. As regras podem ser ativadas, editadas e excluídas no painel de detalhes.

1. No espaço de trabalho *Regras de merchandising*, localize a regra na grade que você deseja exibir e clique no ícone (![Mais seletor](/help/assets/ccdm-shared/recommendations/btn-more.png)).

   Você pode executar qualquer um dos seguintes procedimentos no menu:

   - Editar regra
   - Excluir regra
   - Ativar/desativar regra

## Ativar ou desativar uma regra {#enable-disable-rule}

1. Localize a regra no espaço de trabalho *Regras de merchandising*.
1. Abrir o **Mais** (...) e selecione **Habilitar Regra** ou **Desabilitar Regra**. Você também pode usar o controle **Habilitado** no painel de detalhes.
1. Confirme o status atualizado. Uma regra ativada com uma data de início futura permanece programada até essa data.

Para uma **regra de supressão de pesquisa**, desabilitar a regra impede que ela bloqueie consultas correspondentes sem excluir suas condições. Outras regras de supressão ativas ainda podem bloquear essas consultas. Para alterar as condições ou datas da regra, selecione **Editar**, revise as alterações e clique em **Salvar e publicar**.

## Descrições da coluna

| Coluna | Descrição |
|--- |--- |
| Nome | O nome da regra. |
| Condições | Identifica o tipo de regra: **Categoria padrão**, **Categoria**, **Pesquisa**, **Padrão** (regra de pesquisa padrão) ou **Supressão** (regra de supressão de pesquisa). |
| Última atualização | A data em que a regra foi atualizada pela última vez. |
| Data inicial | A data de início de uma regra agendada. |
| Data final | A data final de uma regra agendada. |
| Status | O status codificado por cores indica o estado atual da regra. Use o controle Status acima da grade para filtrar regras por status. Valores:<br />Todos os status - Exibe todas as regras independentemente do status.<br />Ativo (azul) - Exibe apenas as regras ativas.<br />Agendado (Laranja) - exibe somente as regras agendadas.<br />Inativo (cinza) - exibe somente regras inativas. |

## Controles

| Controle | Descrição |
|--- |--- |
| Adicionar regra | Abre o [editor de regras](add.md). |
| Exibição de catálogo | Filtra a tabela para regras que se aplicam à exibição do catálogo selecionado. Também define o escopo quando você [cria uma regra](add.md). Opções: *Todas as exibições* ou uma [exibição de catálogo](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/setup/catalog-view) específica. Consulte [exibição do catálogo do Select](#select-catalog-view). |
| Status | Filtra a lista de regras por status. Opções: Todas, Ativas, Inativas, Programadas |
| ![Seletor de coluna](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png) | Especifica as colunas que ficam visíveis na grade. Opções: Última atualização, Data inicial, Data final, Status |
| Pesquisar | Pesquisa uma regra por nome completo ou correspondência parcial. |
| ![Mais seletor](/help/assets/ccdm-shared/recommendations/btn-more.png) | Exibe um menu de mais ações que podem ser aplicadas à regra selecionada. Opções: Editar, Exibir detalhes, Excluir |

## Detalhes da regra

| Campo | Descrição |
|--- |--- |
| Status | O status atual da regra. |
| Condições | A consulta de pesquisa que descreve as condições associadas à regra. |
| Data de início | A data em que a regra entra em vigor, se programada. |
| Data final | A data em que a regra expira, se programada. |
| Descrição | Uma breve descrição da regra. |
| Última atualização | A data e a hora em que a regra foi atualizada pela última vez. |
| Ativado | Um controle que altera o status da regra. Opções: Ativado / Desativado |

## Exibição do catálogo do Select

O seletor **[!UICONTROL Catalog view]** na página Regras de merchandising faz duas coisas:

1. **Filtra a tabela** - Mostra somente as regras (e seus detalhes) que se aplicam à exibição do catálogo selecionado.
1. **Define o escopo das novas regras** - Quando você [cria uma regra](add.md), a exibição de catálogo selecionada é usada como escopo da regra. As opções são *Todas as exibições* ou uma [exibição de catálogo](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/setup/catalog-view) específica.

   - **Todas as exibições** - A regra se aplica a todas as exibições de catálogo. O comportamento de pesquisa e classificação é o mesmo em todas as lojas que usam o catálogo.
   - **Exibição de catálogo** - A regra se aplica somente à exibição de catálogo selecionada (por exemplo, uma vitrine, região, revendedor ou marca). Use isso quando diferentes exibições de catálogo precisarem de lógica de merchandising diferente.

Para obter detalhes sobre como criar uma regra e definir seu escopo, consulte [Criar e gerenciar regras](add.md).

### Por que criar uma regra por exibição de catálogo?

Crie regras por exibição de catálogo quando diferentes lojas, regiões ou marcas precisarem de diferentes comportamentos de pesquisa e classificação. Exemplos:

- **Redes de distribuidor ou revendedor** - Cada distribuidor tem sua própria exibição de catálogo; você deseja produtos diferentes fixados, aumentados ou enterrados por distribuidor.
- **Várias regiões** - Exibições de catálogo separadas para a UE, os EUA ou outras regiões com regras de merchandising específicas de região.
- **Várias marcas** - Cada marca tem sua própria exibição de catálogo e você deseja regras específicas da marca (por exemplo, diferentes classificações padrão ou produtos promovidos por marca).

Os dados comportamentais que alimentam a [classificação inteligente](add.md#intelligent-ranking) (como mais vistos, mais comprados, tendências) são calculados por exibição de catálogo por padrão. As regras que usam classificação inteligente, portanto, refletem o comportamento do comprador da visualização de catálogo. Quando sua conta tem um grande número de visualizações de catálogo, o sistema pode agregar dados comportamentais globalmente para manter o desempenho; nesse caso, a classificação pode ser influenciada mais por visualizações de catálogo de alto tráfego, e a relevância para visualizações de tráfego mais baixo pode ser reduzida. Consulte [Limites e limites](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/boundaries-limits) para obter os limites atuais.

### Como configurar uma regra por exibição de catálogo

1. No espaço de trabalho *Regras de merchandising*, use a lista suspensa **[!UICONTROL Catalog view]** para selecionar a exibição do catálogo à qual a regra deve se aplicar.
1. Clique em **[!UICONTROL Create rule]**.

   A regra criada tem escopo para a exibição de catálogo selecionada.
1. Crie sua regra no [editor de regras](add.md).

   No editor, defina as condições, os eventos e os detalhes que se aplicam ao tipo de regra. As regras de supressão de pesquisa usam condições de consulta para bloquear resultados somente na exibição de catálogo selecionada. Eles não alteram a visibilidade do produto por meio da navegação de categoria, páginas de merchandising, recomendações ou URLs diretos do produto.

Não é possível alterar a exibição de catálogo (escopo) de uma regra após sua criação. Para aplicar uma lógica semelhante a outra exibição de catálogo, crie uma nova regra e selecione essa exibição de catálogo antes de criar.
