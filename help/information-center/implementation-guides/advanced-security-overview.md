---
title: Interromper o tráfego indesejado com a segurança avançada
description: Saiba mais sobre a Segurança avançada do Adobe Commerce na infraestrutura em nuvem, o que ela protege, o que não protege e por que ela precisa de configuração para ser eficaz.
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="Somente PaaS" type="Informative" url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplicável a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) somente."
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2b4f6ca02cb62c9df8a8764765dff6779d98e3bf
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 0%
---

# Segurança avançada: pare o tráfego indesejado antes que ele chegue ao seu armazenamento

A Segurança avançada da Adobe Commerce é um complemento opcional que ajuda a proteger a vitrine da sua infraestrutura do Adobe Commerce na nuvem contra tráfego automatizado e de alto volume. Esse tráfego pode interromper as vendas, tornar seu site mais lento e colocar os clientes e seus dados em risco. A Segurança avançada adiciona três proteções na borda da rede, antes que o tráfego chegue ao seu armazenamento: gerenciamento de bot, limitação avançada de taxa e proteção de DDoS da Camada 7 (camada de aplicativo). A Segurança avançada é fornecida pelo Fastly, a rede de entrega de conteúdo (CDN) que já atende seu Commerce na loja da Cloud.

Esta página explica, em nível empresarial, o que a Segurança avançada faz, o que não faz e o que é necessário fazer para aproveitar ao máximo. Para obter detalhes técnicos, consulte o guia [Segurança avançada da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/cdn/advanced-security).

>[!BEGINSHADEBOX]

**Três coisas que você deve saber antes de começar**

1. **A Segurança Avançada está disponível somente para o Adobe Commerce na Infraestrutura em Nuvem (PaaS).** Ele requer uma assinatura ativa do Commerce na infraestrutura em nuvem e está disponível por um custo adicional.

1. **Habilitar é a primeira etapa, não a última.** A Segurança avançada começa com uma linha de base de proteção. Para ser eficiente para sua loja, o gerenciamento de bot e as regras de limitação de taxa precisam ser configurados para seu tráfego e caso de uso.

1. **É uma camada de segurança, não toda a sua segurança.** A Segurança avançada protege sua loja do tráfego de bot, se configurada com desafios de limitação de taxa, dinâmicos ou de navegador, com base no padrão do tráfego. Funciona junto com outras proteções e práticas de segurança e não as substitui.

>[!ENDSHADEBOX]

## O que a Segurança avançada faz

A Segurança avançada se concentra no tráfego que chega à sua loja e em decidir o que fazer com ele antes que chegue à loja.

- **Gerenciamento de bot**—Distingue visitantes automáticos úteis, como rastreadores de mecanismo de pesquisa, dos prejudiciais e decide como lidar com cada um deles: permitir, bloquear, desafiar ou limitar. Ele ajuda com tentativas automatizadas de logon, tomada de conta e criação de contas falsas, testes de cartão, raspagem de conteúdo, acumulação de inventário e rastreadores de IA indesejados.

- **Limitação avançada de taxa**—Limita a frequência com que um visitante pode repetir solicitações para páginas, APIs e recursos específicos. É mais útil quando o tráfego indesejado é distribuído por muitos endereços e não pode ser interrompido por meio do bloqueio de IPs individuais.

- **Proteção de DDoS de Camada 7**—Absorve uma grande quantidade de solicitações projetadas para sobrecarregar sua loja, trabalhando automaticamente na borda. Isso se baseia na proteção de DDoS das camadas 3 e 4 já incluída no Commerce na infraestrutura em nuvem.

## Habilitar a Segurança avançada é o primeiro passo {#enabling-advanced-security-is-the-first-step}

Quando o Adobe habilita a Segurança avançada no seu projeto, o serviço é ativado e uma política de linha de base é aplicada. Isso inclui o bloqueio do tráfego classificado como um bot suspeito inválido no `sigsci_tags`, que você pode ver no New Relic. Se qualquer outro tráfego precisar ser bloqueado com base em `sigsci_tags`, regras adicionais precisam ser adicionadas.

O gerenciamento de bot e a limitação de taxa são diferentes e precisam ser personalizados. Cada loja tem seu próprio tráfego, páginas e riscos. Para obter a proteção que você espera, essas regras precisam ser personalizadas de acordo com as suas, por exemplo:

- Quais páginas e APIs atraem o tráfego mais indesejado, como logon, criação de conta, check-out, pesquisa ou páginas de produto.

- Que tipo de atividade você está vendo, como tentativas repetidas de logon, remoção de conteúdo ou inscrições falsas em contas.

- Como você deseja que cada tipo de tráfego seja manipulado: bloqueado, desafiado, limitado ou permitido.

- Como você deseja tratar rastreadores e buscadores de IA que acessam seu conteúdo.

Até que essa configuração seja concluída, seu armazenamento terá somente proteção de linha de base e você ainda poderá ver o tráfego indesejado. A Segurança avançada não é um switch que você liga e esquece. Revise-o regularmente, pois os padrões de ataque mudam com o tempo.

A proteção de DDoS de camada 7 funciona automaticamente e não precisa de configuração.

>[!NOTE]
>
>**Como a configuração funciona hoje e o que está planejado.** Atualmente, você solicita alterações de configuração por meio de um [tíquete de Suporte da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket), e a equipe de Suporte as implementa. No início de 2027, a Adobe planeja lançar uma interface de autoatendimento no módulo Fastly para Adobe Commerce, para que você possa gerenciar suas próprias regras de bot.

## Trabalhar com segurança avançada

1. **Avalie suas necessidades.** Use o aplicativo [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview) no New Relic para analisar seus padrões de tráfego e bot e fale com a equipe de conta da Adobe sobre se a Segurança avançada se encaixa.

1. **Comprar.** Entre em contato com sua equipe de conta da Adobe ou representante de vendas da Adobe.

1. **Solicitar habilitação.** Envie um tíquete de suporte que inclua a ID do projeto Commerce na infraestrutura em nuvem e os ambientes a serem habilitados, por exemplo, Produção e Armazenamento temporário. A ativação geralmente é concluída em alguns dias úteis, e a Adobe confirma quais proteções estão ativas.

1. **Solicitar configuração para seu caso de uso.** Envie um tíquete de suporte que descreva o que você está vendo e o que deseja proteger: as páginas ou APIs afetadas, o tipo de atividade e como você deseja que ela seja tratada. O suporte do configura as regras com você.

1. **Monitorar e refinar.** Os eventos de segurança aparecem nos logs CDN encaminhados à sua [conta da New Relic](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management). Revise-as regularmente e envie um tíquete sempre que precisar ajustar as regras. Quando a interface de autoatendimento estiver disponível, você poderá fazer essas alterações sozinho.

>[!TIP]
>
>Ao solicitar a configuração, inclua exemplos dos logs do New Relic e das datas e páginas afetadas. Detalhes específicos ajudam o suporte a configurar regras que se ajustam à sua loja.

## O que está e o que não está incluído

A Segurança avançada é uma camada em uma abordagem de segurança mais ampla. As tabelas a seguir agrupam recursos no que a Segurança avançada adiciona, no que já está incluído na Commerce na infraestrutura em nuvem e no que permanece fora da oferta. Eles são um resumo e não são exaustivos.

### Adicionado pela Segurança avançada (custo adicional, somente PaaS)

| Recurso | O que isso faz pela sua loja | Ação necessária da sua parte |
|---|---|---|
| **Gerenciamento de bot** | Identifica o tráfego automatizado, separa os bots úteis dos perigosos e pode permitir, bloquear, desafiar ou limitar cada um. | **Sim.** Uma regra de linha de base que bloqueia bots inválidos suspeitos está ATIVADA por padrão. Outras regras são configuradas com o Suporte da Adobe para a sua loja.<br><br>A regra padrão bloqueia apenas o tráfego associado a `suspected-bad-bot`. |
| **Gerenciamento de bot de IA** | Detecta rastreadores e buscadores de IA e permite definir políticas para cada um deles. | Verifique o `sigsci_tags` nos logs do New Relic para solicitações mapeadas por rastreador de IA e adicione-o como uma regra para bloqueio ou limitação de taxa. |
| **Limitação avançada de taxa** | Limita solicitações repetidas a páginas, APIs e recursos específicos, inclusive quando o tráfego vem de muitos endereços. | Sim. Configurado com o Suporte da Adobe para as páginas e APIs que você deseja proteger.<br><br>Você precisa fornecer a URL ou o caminho que precisa ter a taxa limitada. Se a limitação da taxa ampla for necessária, ela poderá ser baseada no agente do usuário, no domínio, no regex de caminho, no IP e assim por diante. |
| **Desafios dinâmicos** | Escolhe automaticamente um desafio adequado para visitantes suspeitos, com pouco impacto nos compradores reais. | **Sim, onde necessário.** Configurado com Suporte da Adobe.<br><br>O caso de uso para opção por um desafio de navegador ou desafio dinâmico é quando há ataques distribuídos entre URLs que têm parâmetros de consulta variáveis, como `?query=1&size=5`. |
| **Proteção de DDoS de Camada 7** | Absorve inundações de solicitações de camada de aplicativo na borda antes que elas cheguem ao armazenamento. | Não. Funciona automaticamente depois de habilitado. |

### Já incluído na Adobe Commerce na infraestrutura em nuvem

| Recurso | O que isso faz pela sua loja | Ação necessária da sua parte |
|---|---|---|
| **Proteção de DDoS de Camada 3 e Camada 4** | Protege contra ataques no nível da rede. Ativado automaticamente com o Fastly CDN. | Não. |
| **Firewall do Aplicativo Web (WAF)** | Proteção gerenciada contra ataques comuns a aplicativos da Web, incluindo o OWASP Top Ten. Disponível em ambientes de produção. | Não. Gerenciado pela Adobe. |
| **Controles Fastly VCL existentes** | Regras personalizadas, como bloqueio de IP, geográfico e agente-usuário. A Segurança avançada não os altera e eles continuam trabalhando junto com eles. | Opcional. Você gerencia suas próprias regras. |

### Não faz parte da Segurança avançada

| Recurso | O que isso faz pela sua loja | Ação necessária da sua parte |
|---|---|---|
| **Prevenção de fraudes** | A Segurança avançada protege o tráfego na borda. Não avalia pagamentos ou transações por fraude. | Utilizar uma solução específica de prevenção da fraude. |
| **Gerenciamento de identidade e acesso do cliente** | Gerenciar como clientes e administradores entram e o que podem acessar permanece parte da configuração da sua própria loja. | Use suas práticas e ferramentas de gerenciamento de identidade e acesso. |
| **Conformidade e práticas de segurança de aplicativos** | Programas de desenvolvimento seguro, testes de vulnerabilidade e conformidade normativa estão fora do escopo da Segurança avançada. | Use ferramentas e processos dedicados. |

>[!NOTE]
>
>Nenhum produto de segurança pára todas as ameaças. A Segurança avançada foi projetada para reduzir o impacto do tráfego automatizado e de alto volume sobre sua loja. Ele não substitui um programa de segurança completo. Para obter uma visão geral completa do que a Adobe e os clientes são responsáveis, consulte o [modelo de responsabilidade compartilhada](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/security-and-compliance/shared-responsibility).

## Exemplos de tráfego de bot e opções de ajuste

Abaixo estão alguns exemplos de como você pode usar opções de ajuste com base no padrão de tráfego observado.

| Padrão de tráfego | O que verificar | Recursos disponíveis para uso | Referência |
|---|---|---|---|
| IP único ou conjunto de IPs identificáveis que enviam um grande número de solicitações | Se for um único IP, verifique se há alguma verificação. Se isso não for legítimo, use o bloco de código de país ou o bloco IP com VCLs normais. | Atualização de VCL<br>Blocos de código de país<br>Regra de bloqueio de sinal específico | [Definindo condições da regra](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[Usando sinais do sistema](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| Ataques automatizados em endpoints da REST API sem autenticação adequada | Verifique os endpoints da API e os endpoints de caminho específicos. | Limitação de taxa com base em:<br>IP<br>Agentes do usuário<br>Região<br>Caminho | [Trabalhando com regras avançadas de limitação de taxa](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| Ataques de eliminação de cache usando parâmetros de consulta manipulados | Verifique se a interrupção de cache se deve à navegação filtrada ou a alterações no parâmetro de consulta, como `?size=9&color=red`. | Desafio do navegador ou desafio dinâmico | [Tipos de desafio](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| Rastreadores ou buscadores de IA indesejados que acessam seu conteúdo | Verifique se o tráfego está marcado como rastreador de IA, bot verificado e assim por diante. | Bloquear com base no sinal marcado com `sigsci_tags` | [Usando sinais do sistema](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**Vitrines headless.** Se a sua loja for hospedada ou entregue por um provedor separado, trabalhe com esse provedor para avaliar os recursos de gerenciamento e segurança de bot disponíveis para as páginas da loja. A Segurança avançada se aplica ao tráfego distribuído por meio do projeto Commerce na infraestrutura em nuvem.

## Perguntas frequentes

**A Segurança Avançada está disponível para todas as ofertas da Adobe Commerce?**

Não. Ele está disponível somente para projetos do Adobe Commerce na infraestrutura em nuvem (PaaS).

**Meu armazenamento ficará totalmente protegido assim que a Segurança Avançada for habilitada?**

Você obtém proteção de linha de base e proteção automática de DDoS de camada 7. Para que o gerenciamento de bot e a limitação de taxa sejam eficazes para o seu caso de uso, eles precisam ser configurados para a sua loja. Consulte [Habilitar a Segurança Avançada é a primeira etapa](#enabling-advanced-security-is-the-first-step).

**Posso alterar as configurações sozinho?**

Ainda não. Atualmente, as alterações na configuração são feitas pelo Suporte da Adobe Commerce por meio de um tíquete de suporte. A Adobe planeja lançar uma interface de autoatendimento no módulo Fastly para Adobe Commerce no início de 2027.

**A Segurança Avançada substitui o Firewall do Aplicativo Web?**

Não. Funciona junto com a WAF e a proteção de DDoS de Camada 3 e 4 já incluída no Commerce na infraestrutura em nuvem.

**A Segurança Avançada previne fraudes?**

Não. A Segurança avançada protege sua loja contra tráfego automatizado indesejado. Não inclui a prevenção de fraudes nos pagamentos ou nas transações, portanto, use uma solução de prevenção de fraudes específica para isso.

**Posso ver o que a Segurança Avançada está bloqueando?**

A atividade de gerenciamento de bot e regras de limitação de taxa aparece nos logs CDN encaminhados para sua conta do New Relic. Detalhes sobre o tráfego bloqueado pela proteção de DDoS de camada 7 estão disponíveis no Suporte da Adobe Commerce, mediante solicitação.

## Recursos adicionais

Consulte os recursos a seguir para obter mais informações sobre Segurança Avançada e as diretrizes de segurança relacionadas.

### Segurança avançada

- [Segurança avançada Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [Solicitar Segurança Avançada](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Insights de tráfego do Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### Orientação de segurança relacionada

- [Serviço de Firewall do Aplicativo Web (WAF)](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [Proteção de DDoS de Camada 3 e 4](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [Modelo de responsabilidade compartilhada](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/security-and-compliance/shared-responsibility)

### Suporte

- [Enviar um tíquete de suporte da Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)
