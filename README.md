# AimaneCouissi_CatalogProductGridSkuMultiFilter

[![Latest Stable Version](http://poser.pugx.org/aimanecouissi/module-catalog-product-grid-sku-multi-filter/v)](https://packagist.org/packages/aimanecouissi/module-catalog-product-grid-sku-multi-filter) [![Total Downloads](http://poser.pugx.org/aimanecouissi/module-catalog-product-grid-sku-multi-filter/downloads)](https://packagist.org/packages/aimanecouissi/module-catalog-product-grid-sku-multi-filter) [![Magento Version](https://img.shields.io/badge/magento-2.4.x-E68718)](https://packagist.org/packages/aimanecouissi/module-catalog-product-grid-sku-multi-filter) [![License](http://poser.pugx.org/aimanecouissi/module-catalog-product-grid-sku-multi-filter/license)](https://packagist.org/packages/aimanecouissi/module-catalog-product-grid-sku-multi-filter) [![PHP Version Require](http://poser.pugx.org/aimanecouissi/module-catalog-product-grid-sku-multi-filter/require/php)](https://packagist.org/packages/aimanecouissi/module-catalog-product-grid-sku-multi-filter)

Adds comma-separated **SKU** search to the **Admin → Catalog → Products** grid. The module expands the existing **SKU**
filter so multiple exact SKU values can be submitted in one product grid search.

## Installation

```bash
composer require aimanecouissi/module-catalog-product-grid-sku-multi-filter
bin/magento module:enable AimaneCouissi_CatalogProductGridSkuMultiFilter
bin/magento setup:upgrade
bin/magento cache:flush
```

## Usage

Open the **Admin → Catalog → Products** grid and enter comma-separated values in the **SKU** filter, such as
`ABC-1, DEF-2`. The grid treats the entered tokens as exact SKU values and returns products matching any token;
single-value searches continue through Magento default **SKU** filter behavior.

## Uninstall

```bash
bin/magento module:disable AimaneCouissi_CatalogProductGridSkuMultiFilter
composer remove aimanecouissi/module-catalog-product-grid-sku-multi-filter
bin/magento setup:upgrade
bin/magento cache:flush
```

## Changelog

See [CHANGELOG](CHANGELOG.md) for all recent changes.

## License

[MIT](LICENSE)
