---
title: Pré-requisitos para a Integração do [!DNL Adobe Brand Visibility]
description: Revise os requisitos de acesso, ambiente e vitrine para conectar um catálogo de comércio ao [!DNL Adobe Brand Visibility].
role: Admin, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '234'
ht-degree: 0%
---
# Pré-requisitos para a integração do [!DNL Adobe Brand Visibility]

Confirme esses requisitos antes de conectar um catálogo. Para obter acesso à integração do catálogo de comércio, entre em contato com o Gerente técnico de conta.

## Todas as origens do catálogo {#all-sources}

- **Provisionamento:** sua organização está provisionada para [!DNL Adobe Brand Visibility] e você tem permissão para gerenciar conexões de marca.
- **Escopo:** Você sabe qual marca e exibição de loja devem ser conectadas, incluindo a URL da loja e qualquer localidade ou prefixo de caminho.
- **Ambiente:** Você sabe se está configurando um ambiente de sandbox ou de produção. Não conecte projetos de sandbox a dados de produção do Commerce, a menos que isso seja intencional.
- **Funções:** as funções de usuário no [!DNL Adobe Experience Cloud] e no Commerce fornecem às pessoas que aprovam as implantações as permissões necessárias em ambos os sistemas.
- **Rastreabilidade:** bots orientados por LLM e de agente podem rastrear as URLs de vitrine que você deseja analisar. As regras de robôs, a autenticação, o bloqueio geográfico e a personalização pesada podem reduzir a cobertura. Consulte [Limites e limites](boundaries-limits.md#crawling).

## Requisitos específicos do Source {#source-specific}

| Origem do catálogo | Requisitos adicionais |
| --- | --- |
| [!DNL Adobe Commerce] na infraestrutura de nuvem ou no local, ou [!DNL Adobe Commerce as a Cloud Service] | Os serviços Commerce necessários e a conectividade de catálogo estão ativados e íntegros. Um administrador do Commerce pode fornecer a ID do ambiente, o site, armazenar e armazenar códigos de exibição e uma chave de API. |
| [!DNL Adobe Commerce Optimizer] | O catálogo está disponível e sincronizado em [!DNL Adobe Commerce Optimizer]. Seu Gerente técnico de conta está disponível para concluir a conexão do locatário. |
| Plataforma de comércio de terceiros | Um locatário [!DNL Adobe Commerce Optimizer], um projeto [!DNL Adobe Developer Console] e os serviços de API necessários. Consulte [pré-requisitos de terceiros](connect-to-abv/third-party/overview.md#prerequisites). |

## Próxima etapa {#next-step}

[Escolha um caminho de conexão](connect-to-abv/overview.md).
