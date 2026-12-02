---
name: publish-information-center-article
description: Prepare e publique Insights do Adobe Commerce Information Center e artigos de orientação dos tíquetes de entrada da Jira, incluindo artigos enviados em um épico. Use quando solicitado a executar o pipeline de publicação do Centro de informações, preparar um artigo de entrada para publicação ou publicar um artigo de insights e orientação. Preserve o conteúdo enviado, valide as diretrizes do Experience League, gere relatórios de revisão, confirme alterações no escopo e abra uma solicitação de pull com o rótulo de novo tópico.
argument-hint: "Jira article ticket URL or key, and optional epic key"
source-git-commit: a1d0cb477b877620a08e5b247837f7114bd1b685
workflow-type: tm+mt
source-wordcount: '1793'
ht-degree: 0%
---

# Pipeline de publicação de artigos do Centro de informações

## Entradas e salvaguardas

- Exigir um URL ou chave do tíquete de artigo. Leia a descrição, o material de origem, os anexos, o posicionamento sugerido, os detalhes do autor, os revisores e o tempo de publicação.
- Se um épico for fornecido, identifique os tíquetes de artigo e execute este pipeline para cada artigo solicitado. Não invente uma imagem épica nem processe tíquetes não solicitados.
- Inspecione a ramificação, a orientação do repositório e a árvore de trabalho antes de editar. Preservar alterações não relacionadas e arquivos somente de preparo pertencentes a esta publicação.
- Use uma ramificação de artigo dedicada. Confirme a ramificação do público-alvo ou o tempo de publicação com o usuário se o artigo descrever um recurso não liberado.
- Preserve o conteúdo enviado, as solicitações, os exemplos, os pedidos e a voz do autor. Não reescreva para estilizar, encurtar, expandir ou reorganizar o conteúdo sem aprovação explícita.
- Corrija erros gramaticais ou de sintaxe. Corrija as imprecisões técnicas somente com evidências autorizadas; pergunte se uma correção pode mudar de significado ou se as evidências são inconclusivas.
- Antes de agir nos comentários da revisão, apresente as alterações propostas e pergunte ao usuário qual delas aplicar. Não editar, responder ou resolver threads automaticamente. Mantenha as perguntas de conteúdo adiado abertas para o SME e registre as decisões do usuário no relatório de alteração de conteúdo.
- Pergunte sobre informações ausentes ou ambíguas. Não inferir títulos de autor, permissões de foto, metadados não compatíveis, aprovação de origem, status de inicialização ou correções substantivas.
- Mantenha o material de origem interno e os relatórios no espaço de trabalho da sessão, a menos que o usuário solicite outro local apropriado. Nunca coloque URLs internos, credenciais, detalhes de entrada ou material não aprovado em conteúdo publicado ou descrições de PR públicas.
- Use as ferramentas autenticadas disponíveis para a recuperação da origem. Se o acesso falhar, solicite o logon ou o arquivo de origem; nunca substitua uma página de logon, um resumo de pesquisa ou um rascunho reconstruído para o artigo enviado.
- Carregue a estrutura do documento do Adobe aplicável, a sintaxe do Markdown, o estilo editorial, o SEO e a descoberta, a localização, a coesão do conteúdo e as habilidades do glossário do Commerce antes da criação ou validação.

## Processo

### Etapa 1: criar o arquivo Markdown do artigo

1. Recupere o artigo enviado real, não apenas a descrição da entrada. Mantenha uma cópia de origem no espaço de trabalho da sessão para comparação.
1. Leia os artigos representativos e as orientações de governança interna em `help/information-center/guidance-and-insights/`.
1. Use o **posicionamento sugerido** do tíquete para selecionar a subpasta em `help/information-center/guidance-and-insights/`. Pergunte se ele está ausente ou ambíguo.
1. Se a origem for Markdown, crie um novo artigo do Markdown nesse local. Caso contrário, converta a origem para Markdown usando padrões de artigo existentes sem alterar seu significado ou soltar conteúdo.
1. Use um nome de arquivo descritivo, com hífen e minúsculas. Adicione os metadados de título e descrição necessários e a letra H1 em maiúscula.
1. Siga padrões de metadados verificados sem copiar identificadores gerados, como `exl-id`, `TQID` ou carimbos de data e hora de revisão. Use apenas valores de taxonomia verificados.

### Etapa 2: atualizar a visão geral e o índice

1. Adicione um link de artigo descritivo e um resumo com base na origem ao índice de artigos **Iniciar exploração** em `help/information-center/guidance-and-insights/overview.md`. Preservar o cabeçalho e cada entrada e resumo de artigo existente; não substitua o índice nem remova entradas, a menos que o usuário aprove explicitamente.
1. Adicione o artigo em Insights e orientação no `help/information-center/TOC.md`, seguindo a sintaxe, o recuo e a ordem existentes.
1. Preservar as IDs e entradas de seção existentes. Confirme se o artigo está listado apenas uma vez nos sumários e se não tem links locais corrompidos.
1. Compare o índice da visão geral com a ramificação base: todas as entradas existentes devem permanecer e o novo artigo deve aparecer exatamente uma vez. Verifique se a ramificação enviada também contém o índice completo. Diferencie a versão da PR não publicada da página ao vivo; a nova entrada não aparecerá na produção até que as alterações de publicação sejam mescladas e implantadas.
1. Pergunte antes de adicionar uma nova seção de navegação de nível superior, que requer a revisão da arquitetura de informações.

### Etapa 3: gerar e adicionar o banner

1. Inspecione os Insights e banners de orientação existentes quanto a dimensões, paleta, composição e marcação de artigo.
1. Gere um banner original inspirado no artigo enviado. Um SVG independente é adequado quando corresponde a padrões existentes.
1. Armazene-o em `help/information-center/assets/guidance-and-insights/` com um nome de arquivo descritivo e faça referência a ele no artigo.
1. Copie os números de artigo fornecidos na mesma pasta de ativos sem alterar os originais. Renomeie as cópias com base em seu conteúdo, usando nomes com hifenização em minúsculas e atualize todas as referências de artigo. Verifique as cópias idênticas de bytes antes de confirmar. Se um gancho de repositório existente otimizá-los sem perda, verifique as dimensões idênticas e os pixels decodificados posteriormente; pergunte antes de aceitar qualquer alteração visual.
1. Adicionar texto alternativo descritivo. Mantenha os ativos dentro dos limites de tamanho do Experience League, evite dependências externas ou conteúdo executável do SVG e mantenha a origem editável, quando aplicável.
1. Renderize e inspecione o banner quanto a legibilidade, recorte, contraste e consistência. Não reclame validação visual se somente as verificações de origem ou XML forem possíveis.
1. Pergunte sobre identidade visual, imagens, permissões ou tratamento de texto incerto.

### Etapa 4: adicionar a linha de identificação do autor

1. Siga o padrão de artigo existente para o posicionamento de byline e a tabela do HTML.
1. Use o nome do autor verificado e o título da publicação. Pergunte se a função fornecida é abreviada ou se o título público desejado não está claro.
1. Procure `help/information-center/assets/guidance-and-insights/` pelo retrato do autor.
1. Se a imagem estiver ausente, peça ao usuário para adicioná-la; não invente um retrato ou substitua a imagem de outra pessoa.
1. Se o retrato relevante não for rastreado ou sua aprovação não estiver clara, confirme se é o ativo de publicação pretendido antes de incluí-lo.
1. Use o texto alternativo de retrato descritivo e corresponda às dimensões de imagem existentes.

### Etapa 5: Validar e relatar

Gerar um relatório de validação inicial do Experience League antes de corrigir resultados. Salve-o no espaço de trabalho da sessão e exiba-o ao usuário.

Para cada constatação, incluir a gravidade, o ficheiro e a linha, os elementos de prova citados, a regra ou fonte técnica pertinente, a correção proposta e se é necessária a aprovação do utilizador.

Verificar:

- Metadados obrigatórios, valores de campo documentados, limites de título e descrição, alinhamento H1 e identificadores gerados.
- Hierarquia de cabeçalho, âncoras, suporte ao Markdown e HTML, formatação de lista, fronteiras de código e sintaxe de componente ExL.
- Navegação, links de entrada, caminhos locais, links externos, referências de imagem, texto alternativo, tamanhos de ativos e renderização de banner/linha.
- Gramática, ortografia, pontuação, capitalização, terminologia, tags de localização, clareza e coesão de conteúdo.
- Reivindicações técnicas sobre documentação de produto autorizada ou material de origem aprovado, incluindo disponibilidade e tempo de lançamento.
- Fidelidade para a fonte enviada: sem omissões, declarações adicionadas, alterações de significado não intencionais ou edições não relacionadas.

Distinguir bloqueadores de publicação de resultados de estilo consultivo. Relate preocupações estilísticas sem reescrever silenciosamente o artigo. Usar ferramentas de validação existentes quando disponíveis; identificar explicitamente verificações manuais e verificações indisponíveis. Não trate a renderização da pré-visualização como prova de compatibilidade com o Experience League.

### Etapa 6: corrigir achados

1. Corrija erros inequívocos de gramática, sintaxe, formatação, link, metadados e fiação de ativos sem alterar o significado.
1. Pergunte ao usuário sobre edições substantivas, correções técnicas incertas, evidências ausentes ou regravações estilísticas.
1. Revalidar as superfícies afetadas e comparar com a origem retida.
1. Atualize o relatório com conclusões fixas, aprovadas, adiadas e bloqueadas. Não marque o artigo como pronto para publicação enquanto os bloqueadores permanecerem.

### Etapa 7: confirmar o artigo preparado

1. Verifique se as alterações do artigo com escopo estão prontas e se o trabalho não relacionado foi excluído.
1. Prepare somente o artigo, a visão geral, o índice, os ativos aprovados e a habilidade de publicação se ele tiver sido criado ou atualizado para esta tarefa.
1. Confirme com a ID de tíquete do artigo e uma mensagem descritiva. Inclua o trailer de coautor necessário.
1. Permitir a conclusão de ganchos de repositório existentes. Inspecione os resultados e revalide quaisquer ativos transformados antes de continuar.

### Etapa 8: revisar alterações confirmadas

1. Revise todas as alterações confirmadas para esta publicação, incluindo o artigo completo, a visão geral, o índice, o subtítulo, o banner e as alterações do fluxo de trabalho.
1. Revise em relação à origem retida e à orientação aplicável do ExL, não apenas o resumo de diferenças.
1. Crie um relatório de revisão de alteração confirmada no espaço de trabalho da sessão com evidências, erros e limitações de validação.
1. Apresentar as conclusões e as alterações propostas ao usuário antes de aplicar as correções de revisão. Aplique somente correções aprovadas; não suponha.
1. Revalidar correções e atualizar o relatório.

### Etapa 9: Confirmar correções de revisão

Confirme quaisquer novas correções com escopo com uma mensagem descritiva e o trailer de coautor necessário. Se nenhuma correção for necessária, registre esse resultado em vez de criar uma confirmação vazia.

### Etapa 10: gerar o corpo da PR

1. Chamar `create-pr-body`.
1. Comparar alterações de ramificação confirmadas com a base confirmada; excluir alterações de árvore de trabalho não relacionadas.
1. Siga o modelo de PR do repositório e os requisitos de contribuição. Invocar `exl-construct-product-url` para as páginas afetadas do Experience League.
1. Inclua URLs de fonte específica, página afetada completa, a ID do tíquete simples, o status de validação e qualquer lançamento ou portal de revisor pendente.
1. Inclua a lista de verificação de rótulo `new-topic` necessária e o resumo de Novidades qualificado. Mantenha os URLs internos fora do corpo da PR.
1. Salve o corpo gerado no espaço de trabalho da sessão.

### Etapa 11: confirmar as alterações restantes e enviar

1. Confirme quaisquer alterações de escopo restantes; não crie um relatório de sessão de confirmação ou confirmação vazio apenas para atender a essa etapa.
1. Se o conteúdo confirmado for alterado após a geração do corpo, gere novamente o corpo da PR.
1. Verifique o conteúdo da ramificação final e empurre a ramificação dedicada para o controle remoto apropriado sem forçar.
1. Não inclua arquivos não rastreados não relacionados ou corrija confirmações existentes sem aprovação explícita.

### Etapa 12: criar a PR

1. Chame `create-pull-request` e crie a PR usando o corpo gerado e a ramificação base confirmada.
1. Adicione o rótulo `new-topic` exato e verifique se ele está presente.
1. Verifique o cabeçalho, a base, o corpo, os rótulos e o status de validação da PR remota. Relate com precisão as verificações pendentes ou com falha.
1. Retorne o link da PR, os links do relatório de validação e revisão e qualquer portal de publicação restante.
1. Não mescle automaticamente ou represente a criação de PR como publicação de produção.

### Etapa 13: Anexar relatórios de publicação ao Jira

1. Crie dois relatórios separados do Markdown para o tíquete de artigo:
   - **Correções de validação ExL:** listar erros realmente corrigidos, com evidências e verificação antes/depois. Distinguir verificações de diretrizes manuais dos resultados automatizados de linhas ou pipelines. Mantenha os achados não resolvidos separados; nunca liste um problema adiado como corrigido.
   - **Alterações de conteúdo e algumas perguntas:** compare a origem enviada com o artigo atual. Registrar alterações de prosa, metadados, cabeçalho, formatação, linha de orientação, imagem e texto alternativo. Diferencie edições de pipeline de alterações de colaborador posteriores e sinalize as alterações e os comentários de revisão não resolvidos para aprovação do SME.
1. Inclua o link da PR, o caminho do artigo, a confirmação revisada, o status de validação, as decisões do usuário e os portais de publicação/GA pendentes. Não alegue que o artigo não foi alterado ou foi totalmente aprovado se confirmações posteriores alterarem seu significado.
1. Salve os relatórios no espaço de trabalho da sessão; não confirme relatórios de revisão interna no conteúdo publicado.
1. Verifique os anexos e comentários existentes do tíquete para evitar a duplicação de relatórios. Anexe ambos os relatórios ao tíquete de artigo usando uma ferramenta Jira autenticada.
1. Adicione um comentário Jira explicando a finalidade de cada relatório, nomeando os anexos e solicitando respostas para as perguntas pendentes sobre o SME. Declarar explicitamente a retenção de mesclagem.
1. Verifique se os anexos e o comentário explicativo foram armazenados. Se um upload atingir o tempo limite, verifique os anexos antes de tentar novamente.
1. Se alterações posteriores afetarem os relatórios, anexe atualizações com versões claras e identifique quais relatórios anteriores eles substituem. Exiba os links do relatório e as perguntas restantes para o usuário.
