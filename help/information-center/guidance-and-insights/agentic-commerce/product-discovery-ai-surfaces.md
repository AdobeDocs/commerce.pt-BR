---
title: Descoberta de produtos em superfícies de IA
description: Saiba como os fatos do produto Adobe Commerce e o conteúdo focado no comprador ajudam os sistemas de IA a descobrir, entender e recomendar produtos que correspondem à intenção do comprador.
role: Admin, Developer, Leader, User
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 3d590bd443912e9986d5df3f89f8a25d969335de
workflow-type: tm+mt
source-wordcount: '2241'
ht-degree: 0%
---

# Descoberta de produtos em superfícies de IA

![Os fatos do catálogo de produtos e as narrativas focadas no comprador conectam o enriquecimento do PDP e o enriquecimento do catálogo à descoberta assistida por IA](../../assets/guidance-and-insights/agentic-commerce-product-discovery-hero.svg "Descoberta de produtos em superfícies de IA"){width="800"}

<table style="table-layout:auto">
<tr style="border: 0;">
   <td valign="middle" style="vertical-align: middle;"><img alt="Retrato de Alex Jose" src="../../assets/guidance-and-insights/alex-jose-profile-pic.png" width="96"><br><strong>Alex Jose</strong><br><em>Gerente de Produto Sênior</em></td>
</tr>
</table>

## Transformar os dados do catálogo de produtos em um ativo estratégico para descoberta de IA e aquisição de clientes

Imagine um comprador procurando um novo sofá. Em vez de visitar vários sites de mobília, navegar por categorias e comparar as especificações do produto, eles perguntam a um assistente de IA:

>[!BEGINSHADEBOX]

&quot;Preciso de um sofá confortável e resistente a manchas para um pequeno apartamento que possa suportar dois cachorros, custe menos de US$ 1.500 e esteja disponível em cinza claro.&quot;

>[!ENDSHADEBOX]

Em segundos, o comprador recebe um conjunto preparado de recomendações de produto.

Seu catálogo pode conter exatamente o que este comprador precisa. Mas se o assistente de IA não conseguir acessar as características do produto ou entender como ele atende às necessidades do comprador, o produto pode nunca entrar no conjunto de considerações.

A oportunidade de influenciar uma decisão de compra pode ser perdida antes mesmo que o comprador visite sua loja.

A pesquisa [de outubro de 2026 da Adobe](https://business.adobe.com/br/blog/ai-traffic-higher-revenue-per-visit-retail-holiday) mostra que o tráfego referenciado por IA para sites de varejo dos EUA cresceu 71% ano após ano em setembro de 2026. Essas visitas geraram 83% mais receita por visita do que o tráfego de fontes que não são de IA.

Para as empresas comerciais, isso representa mais do que uma fonte emergente de tráfego. Ele introduz um novo ambiente competitivo em que a capacidade dos sistemas de IA de descobrir, entender e recomendar produtos se torna cada vez mais importante para a aquisição de clientes.

## Os compradores descrevem os problemas. A IA descobre produtos

A descoberta tradicional de produtos geralmente exige que os compradores traduzam suas necessidades em terminologia de produto. Eles identificam uma categoria, pesquisam palavras-chave, aplicam filtros e avaliam produtos individuais.

A IA de conversa altera essa dinâmica. Os compradores podem descrever o resultado desejado, as circunstâncias pessoais, as preferências e as restrições sem necessariamente saber quais produtos ou especificações técnicas abordam eles.

![Um infográfico de comparação em duas colunas contrasta a descoberta tradicional de produtos baseada em palavras-chave com a descoberta orientada por IA para sapatos de trilha à prova d&#39;água. Os painéis azul e laranja mostram uma comparação manual entre o produto e uma filtragem do assistente de IA para impermeabilização, adequação a trilhas, suporte a tornozelos e um preço abaixo de US$ 150, com um banner na parte inferior observando a crescente responsabilidade pela adequação do produto.](../../assets/guidance-and-insights/agentic-commerce-keyword-vs-intent-discovery.png){width="800" zoomable="yes"}

*Figura 1. Da pesquisa de palavra-chave à descoberta orientada por intenção.*

Considere como isso se manifesta em diferentes setores:

- Cada consulta combina várias dimensões de intenção: requisitos funcionais, uso pretendido, condições ambientais, preferências pessoais e restrições comerciais.
- O comprador não precisa mais entender o catálogo de produtos para descobrir o produto certo. Em vez disso, o assistente de IA precisa entender o catálogo de produtos para atender o comprador.

Isso transfere uma parte significativa da avaliação do produto do comprador para o assistente de IA.

## Descoberta de produtos sem marca: expandir o público endereçável

Uma das oportunidades comerciais mais significativas na descoberta de produtos orientada por IA está em consultas sem marca.

Quando um comprador procura uma marca ou produto específico, ele já estabeleceu um certo nível de conscientização. Quando descrevem um problema sem especificar uma marca, o conjunto de considerações permanece em aberto.

Considere estas duas consultas:

- Marca: &quot;Qual sofá da Marca A é melhor para os donos de animais de estimação?&quot;
- Sem marca: &quot;Qual é o melhor sofá modular para uma casa com dois cães grandes?&quot;

A segunda query cria uma oportunidade para marcas das quais o comprador talvez nunca tenha ouvido falar.

![O Infographic compara a descoberta de marcas (azul) à descoberta de marcas (pêssego) para mostrar como pesquisas amplas em sofás podem ajudar os compradores a encontrar opções que vão além das marcas conhecidas. As setas rastreiam cada caminho: as pesquisas da Marca A mostram três sofás com preço entre US$ 1.299 e US$ 1.699, enquanto uma consulta de sofás modulares para uma família com dois cães grandes superam opções que aceitam animais de estimação de várias marcas, com preço entre US$ 1.399 e US$ 1.599.](../../assets/guidance-and-insights/agentic-commerce-branded-vs-unbranded-discovery.png){width="800" zoomable="yes"}

*Figura 2. Descoberta com marca versus sem marca.*

Para as marcas emergentes, isso cria oportunidades de competir além do reconhecimento da marca estabelecida. Para empresas já estabelecidas, ela cria oportunidades para alcançar novos segmentos de clientes e introduzir os produtos existentes em cenários de compra que tradicionalmente não tinham como alvo.

Um fabricante que vende equipamento comercial durável, por exemplo, pode tornar-se relevante para um proprietário de pequena empresa que compreenda os seus requisitos operacionais, mas não esteja familiarizado com os fabricantes que servem esse mercado.

As características do produto e sua relevância para a intenção do comprador tornam-se diferenciais competitivos importantes.

Mas a concretização desta oportunidade exige que sejam abordadas duas lacunas fundamentais na forma como as informações sobre os produtos são comunicadas à IA.

## Dois desafios que limitam a descoberta de produtos em superfícies de IA

### As informações do produto são visíveis aos compradores, mas não necessariamente à IA

As empresas do Commerce investem pesado na criação de experiências ricas e interativas na loja. As páginas de detalhes do produto geralmente contêm informações abrangentes distribuídas entre seletores de variantes, seções expansíveis, guias de dimensionamento, ferramentas de configuração, pop-ups e recursos vinculados.

Essas experiências funcionam bem para compradores humanos. No entanto, os rastreadores de IA podem não interagir com esses componentes ou recuperar informações carregadas dinamicamente da mesma maneira.

Considere um forno de convecção comercial configurável.

Sua página de detalhes do produto contém informações sobre configurações elétricas, tamanhos de bandeja de chapa compatíveis, capacidade, dimensões e acessórios disponíveis. Algumas informações são exibidas somente após selecionar uma configuração, enquanto outras especificações estão disponíveis por meio de seções expansíveis.

Um rastreador de IA pode recuperar o nome do produto, a descrição e o preço sem acessar os detalhes específicos da configuração.

![Um modelo que compara as informações do produto visíveis aos compradores com os dados que um rastreador de IA pode recuperar para um forno de convecção comercial de US$ 1.499. O modo de exibição do consumidor lista a capacidade de 208 V e semimagrande, enquanto as marcas de dados de tensão e compatibilidade da bandeja são rastreadas como &quot;Não encontrado&quot;, solicitando um aviso de que os detalhes principais estão ausentes.](../../assets/guidance-and-insights/agentic-commerce-product-information-ai-accessibility.png){width="800" zoomable="yes"}

*Figura 3. Quando as informações do produto estão visíveis para os compradores, mas não para a IA.*

Quando o proprietário de um café solicita um forno de bancada compatível com uma conexão elétrica de 208 V, o assistente pode ignorar um produto adequado, pois não é possível estabelecer se a configuração necessária existe.

O comerciante não tem um problema de sortimento de produtos. Eles têm um problema de acessibilidade das informações do produto.

Os dados estruturados tradicionais permanecem importantes, mas os comerciantes também devem considerar se a profundidade das informações expostas representa com precisão a complexidade de seus produtos.

Essa complexidade torna-se significativa para empresas com produtos configuráveis, combinações extensas de variantes ou catálogos com muitas especificações.

### As especificações do produto nem sempre comunicam o valor do produto

Mesmo quando os sistemas de IA podem acessar informações do produto, um segundo desafio permanece: entender por que o produto é relevante para um comprador específico.

Os catálogos de produtos geralmente são organizados em torno de características técnicas, classificações operacionais e atributos padronizados. Os compradores, no entanto, expressam a demanda através de problemas, experiências e resultados desejados.

Considere os seguintes produtos de mobília:

Nome original do produto: sofá modular de três lugares

Atributos do produto:

- Largura: 82 polegadas
- Estofamento: tecido de desempenho
- Capas: removível e lavável por máquina
- Configuração: modular
- Cor: cinza claro

Um comprador pode perguntar:

>[!BEGINSHADEBOX]

&quot;Estou me mudando para um pequeno apartamento e preciso de um sofá que seja fácil de limpar e que possa ser adaptado se eu me mudar para uma casa maior.&quot;

>[!ENDSHADEBOX]

Uma descrição do produto que comunica essa relação pode informar:

>[!BEGINSHADEBOX]

&quot;Um sofá modular compacto projetado para espaços de vida menores, com tampas removíveis laváveis por máquina para facilitar a limpeza diária. Sua configuração modular oferece flexibilidade para reorganizar os assentos à medida que seu espaço de trabalho muda.&quot;

>[!ENDSHADEBOX]

![Este infográfico de três colunas mostra como os atributos de produto de um sofá modular cinza-claro se traduzem em valor de comprador, passando de &quot;Atributos de produto&quot; para &quot;O que esses atributos significam&quot; e &quot;Intenção do comprador&quot;. Painéis azuis e laranja conectam detalhes como largura de 82 polegadas, tecido de desempenho, capas removíveis, lavabilidade de máquina e configuração modular para benefícios como a adaptação a espaços pequenos e a adaptação às necessidades em constante mudança, terminando com um comprador que busca um sofá fácil de limpar para um pequeno apartamento.](../../assets/guidance-and-insights/agentic-commerce-product-attributes-shopper-value.png){width="800" zoomable="yes"}

*Figura 4. Dos atributos técnicos ao valor do comprador.*

O produto subjacente não foi alterado. O que mudou é quão explicitamente seu valor é comunicado.

Esta distinção é importante. Os sistemas de IA não devem depender totalmente da inferência para determinar quais problemas um produto resolve. Descrições claras e factualmente fundamentadas dos produtos podem reduzir a ambiguidade e melhorar a forma como os produtos são adaptados às necessidades relevantes.

O objetivo não é gerar descrições mais longas ou adicionar mais palavras-chave. É comunicar relações significativas entre características do produto, benefícios e uso pretendido.

## Uma abordagem em duas frentes para a descoberta de produtos orientada por IA com o Adobe Commerce

Uma estratégia eficaz de detecção de produtos requer fatos acessíveis sobre os produtos e narrativas significativas sobre os produtos.

O Adobe Commerce atende a esses requisitos complementares por meio de dois recursos nativos: Enriquecimento da página de detalhes do produto (PDP) e Enriquecimento do catálogo.

![Um infográfico de três painéis explica como o Enriquecimento de PDP azul melhora a acessibilidade do produto e o Enriquecimento do Catálogo laranja melhora a compreensão do produto para a descoberta de produtos orientada por IA, com um catálogo Adobe Commerce no centro. Os cartões azuis e laranja listam fatos, atributos, variantes, preços, inventário, descrições focadas no comprador, benefícios e atualizações de revisão; um banner inferior diz que fatos acessíveis e narrativas significativas melhoram a descoberta.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-enrichment.png){width="800" zoomable="yes"}

*Figura 5. Duas abordagens complementares para a descoberta de produtos orientada por IA.*

### Enriquecimento de PDP: torne as características do seu produto visíveis

O [Enriquecimento da página de detalhes do produto](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment) ajuda os rastreadores de IA a acessar uma representação mais completa das informações disponíveis no catálogo de comércio.

O Adobe Commerce gera uma carga de dados estruturados do produto contendo informações como atributos, especificações, variantes, opções e relacionamentos de categoria do produto.

Por meio da tecnologia Otimize at Edge, essas informações são acessíveis aos rastreadores de IA sem alterar a experiência da vitrine visível para os humanos.

Considere um comerciante de calçados que vende um tênis de corrida com várias configurações de tamanho, cor e material.

Em vez de depender de um rastreador de IA para interagir com seletores de variantes individuais, o enriquecimento da PDP fornece uma representação estruturada das características e configurações relevantes do produto.

![Um infográfico de três painéis mostra como o Enriquecimento de PDP torna os dados de produtos do Adobe Commerce acessíveis à IA, preservando a experiência de vitrine de compradores humanos. Painéis azuis e laranja rastreiam os fatos do TrailGuard Running Shoe — desde dados ocultos do produto até detalhes estruturados do produto — usando setas para mostrar visualizações inalteradas do comprador e o acesso de um rastreador de IA a atributos como preço, material e inventário.](../../assets/guidance-and-insights/agentic-commerce-pdp-enrichment-ai-accessibility.png){width="800" zoomable="yes"}

*Figura 6. O Enriquecimento de PDP torna os fatos do produto acessíveis à IA.*

Para comerciantes, isso ajuda a:

- Maximize a acessibilidade das informações do produto para os rastreadores de IA.
- Melhorar a representação de produtos complexos e suas configurações disponíveis.
- Habilite os sistemas de IA para avaliar os produtos em relação aos requisitos mais detalhados do comprador sem reprojetar a loja.

### Enriquecimento do catálogo: conectar as características do produto à intenção do comprador

O [Enriquecimento do catálogo](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment) ajuda os comerciantes a melhorar o modo como os produtos são compreendidos, transformando as informações existentes do produto em nomes e descrições focados no comprador.

O recurso usa informações de catálogo para gerar conteúdo que comunica benefícios, recursos e aplicativos reais do produto.

Considere um comerciante vendendo um forno de convecção comercial. Seus atributos técnicos incluem um fator de forma de bancada, compatibilidade de bandeja de folha de meio tamanho e uma configuração elétrica de 208 V.

Uma descrição enriquecida pode comunicar explicitamente a sua adequação para cozinhas comerciais com espaço de instalação limitado e infraestrutura elétrica compatível.

Isso torna o aplicativo potencial do produto mais claro para os compradores e assistentes de IA sem introduzir declarações de produto sem suporte.

Diferentemente do Enriquecimento de PDP, as alterações aprovadas no Enriquecimento do catálogo são gravadas diretamente no catálogo do Adobe Commerce. As vitrines e outros canais de vendas que consomem esses campos comunicam o mesmo conteúdo de produto aprimorado.

Os comerciantes mantêm controle sobre o processo, revisando, editando e aprovando as alterações sugeridas antes da implantação.

![Este infográfico compara uma lista de produtos antes e depois do enriquecimento do catálogo, mostrando um forno de convecção de metade do tamanho com 208 V de potência, capacidade de meia-folha e construção de aço inoxidável. Os painéis azul e laranja contrastam especificações esparsas com uma descrição detalhada para cozinhas com restrição de espaço, destacando a clareza com que os detalhes do produto conectam o comprador ao valor do produto.](../../assets/guidance-and-insights/agentic-commerce-catalog-enrichment-shopper-intent.png){width="800" zoomable="yes"}

*Figura 7. O Enriquecimento do Catálogo melhora o modo como os produtos são entendidos.*

## Tornar a descoberta de produtos uma disciplina contínua de merchandising

As necessidades do comprador não são estáticas. Eventos sazonais, preferências em mudança, casos de uso emergentes e novos produtos criam continuamente oportunidades de descoberta.

Um comerciante de móveis que se prepara para a temporada de volta à escola pode priorizar mesas compactas e assentos adequados para alojamento estudantil. Um comerciante de calçado que se prepara para o inverno pode concentrar-se em produtos com características verificadas de resistência às intempéries.

A [Governança de marca](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/ai-product-discovery/catalog-enrichment/brand-governance) permite que os comerciantes definam requisitos para o conteúdo de catálogo gerado, incluindo tom, terminologia, capitalização e regras específicas de campanha. O Adobe Commerce permite que os comerciantes priorizem o enriquecimento por meio de sinais de tráfego agênticos ou selecionem manualmente os produtos para iniciativas comerciais específicas.

Isso torna o enriquecimento do produto uma atividade contínua controlada pelo comerciante em vez de um exercício único de otimização de conteúdo.

O ![diagrama infográfico apresenta o Ciclo de Vida da Descoberta de Produtos como um fluxo de trabalho contínuo e controlado pelo comerciante para a descoberta de produtos orientada por IA. As setas azuis conectam seis estágios — Identificar, Gerar, Revisar, Editar, Implantar e Validar — enquanto os painéis laterais destacam sinais de tráfego agenciais, enriquecimento, governança de marca e priorização de comerciantes de campanhas sazonais e SKUs de alta intenção.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-lifecycle.png){width="800" zoomable="yes"}

*Figura 8. Descoberta de produto como uma disciplina de merchandising em andamento.*

## Comece a preparar sua loja para a descoberta de produtos orientados por IA

Explore os [recursos no Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/ai-product-discovery/guide-overview) para começar:

- [Enriquecimento da Página de Detalhes do Produto](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment): Torne as características de produto estruturadas acessíveis aos rastreadores de IA.
- [Enriquecimento do catálogo](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment): melhore os nomes e descrições dos produtos para alinhá-los melhor à intenção do comprador.

As empresas da Commerce podem começar avaliando seus catálogos em relação a três questões fundamentais:

- *Visibilidade de IA*: os rastreadores de IA podem recuperar os fatos e as configurações do produto que diferenciam sua variedade? Para validar quanto do seu conteúdo PDP pode ser rastreado por IA, instale o [[!DNL AI Content Visibility Checker powered by Adobe Brand Visibility]](https://chromewebstore.google.com/detail/ai-content-visibility-che/jbjngahjjdgonbeinjlepfamjdmdcbcc?hl=en).
- *Relevância*: os nomes e as descrições dos produtos comunicam claramente os problemas que seus produtos solucionam e os compradores que servem?
- *Disponibilidade operacional*: sua organização pode melhorar continuamente o conteúdo do produto em escala, mantendo a precisão e a consistência da marca?
