---
source-git-commit: 09c4e7afffa9cc12bcd7b61bd0678815093d43e6
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.pt-BR/blob/main/help/_includes/ccdm-shared/merchandising/facets/type.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Tipos de facetas

Os aspectos vêm em diversos tipos e aparecem na lista *Filtros* somente quando relevantes. A lista de aspectos disponíveis muda de acordo com os produtos retornados. As seguintes características afetam sua apresentação e comportamento:

- Facetas fixadas — As facetas mais usadas podem ser fixadas no topo da lista. As facetas restantes estão listadas na ordem *Tipo de classificação* depois das facetas fixadas.
- Aspectos dinâmicos — Atributos de produto que o [Adobe AI](https://business.adobe.com/br/ai.html) considera mais relevantes para um conjunto de produtos e uma consulta. O cálculo leva em conta os metadados do atributo de todo o catálogo e determina, no momento da consulta, os aspectos mais relevantes da consulta.
- Facetas de preço — Devolve produtos por faixa de preço. No espaço de trabalho [*Configurações*](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/settings), especifique o número de seleções e o valor do intervalo para cada intervalo de preços. Os valores padrão são 8 seleções com um valor de intervalo de 5. Leva aproximadamente 15 minutos para as configurações atualizadas aparecerem na loja.

## Rótulos de facetas

Você pode editar rótulos de facetas no [espaço de trabalho de facetas](https://experienceleague.adobe.com/pt-br/docs/commerce/optimizer/merchandising/facets/workspace).

## Tipo de classificação

Todas as facetas renderizadas para a loja são classificadas alfabeticamente ou por contagem.

| Tipo de classificação | Descrição |
|--- |--- |
| Em ordem alfabética | Na lista *Filtros* da loja, os aspectos são classificados em ordem alfabética. |
| Contagem | Facetas também podem ser classificadas pelo número de valores encontrados por faceta no conjunto atual de produtos devolvidos. |
