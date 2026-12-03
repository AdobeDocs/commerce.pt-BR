---
title: Instale o módulo de ativação do catálogo MCP do consumidor
description: Instale o módulo de habilitação do Catálogo MCP do Shopper em [!DNL Adobe Commerce] na infraestrutura de nuvem ou localmente para exportar dados do catálogo para o Servidor MCP do Shopper.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '197'
ht-degree: 0%
---

# Instalar o módulo de ativação do Catálogo MCP do consumidor

O módulo de habilitação do Catálogo MCP do Comprador é uma maneira opcional do [!DNL Adobe Commerce] em infraestrutura em nuvem ou implantações locais para disponibilizar dados do catálogo para o Servidor MCP do Comprador. Exporta dados de catálogo da sua instância do Commerce para os serviços SaaS [!DNL Adobe Commerce]. Se você já usa o [!DNL Catalog Service], não precisará desse módulo.

O módulo fornece apenas dados de catálogo. Ele não configura [!DNL Live Search] ou [!DNL Product Recommendations]. Consulte [Configurar os serviços necessários](prerequisites.md#services).

## Antes de começar {#before-you-begin}

- Confirme se sua organização aprova o compartilhamento de informações de catálogo, incluindo produtos, atributos, preços e categorias, com os serviços SaaS da Adobe.
- Confirme se os trabalhos cron e os indexadores estão em execução.

## Instalar o módulo {#install}

1. Adicione e instale o módulo:

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. Configure as chaves da API do Commerce Services Connector.

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. Iniciar a sincronização do catálogo inicial:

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

A sincronização inicial pode levar de aproximadamente 30 minutos a várias horas, dependendo do tamanho e da complexidade do catálogo.

Para obter detalhes sobre como o módulo lida com tipos de produtos personalizados, consulte [Suporte para tipos de produtos personalizados na exportação de dados do catálogo SaaS](/help/data-export/custom-product-types.md).

## Próxima etapa {#next-step}

[Conectar-se ao Servidor MCP do Comprador](connect.md)
