# MageSuite_ProductVariants

## Overview

- Module: `MageSuite_ProductVariants`
- Namespace: `MageSuite\ProductVariants`
- Package: `creativestyle/magesuite-product-variants`
- GitLab repo: `magesuite/product-variants`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Catalog`: product collection, image helper, EAV attribute of the variant group
  - `Magento_InventoryCatalog` (not declared in `module.xml`): `GetStockIdForCurrentWebsite` for the in-stock filter
  - theme-creativeshop (frontend): `src/MageSuite_ProductVariants/index.ts` styles the switcher and is imported in the PDP entry
- Admin config: MageSuite tab, section `product_variants`
- ACL: `MageSuite_ProductVariants::config_productvariants`
- Config reader: `Helper/Configuration.php`

## Summary

Shows a "Product variants" dropdown on the product page that links to all other enabled products sharing the same value of a configurable variant group attribute (default `article_group_id`), each with image and a short name. Short names are built by stripping the words common to all variant names (prefix, suffix or both) or taken from the `variant_name` attribute, and out-of-stock variants can be hidden via the MSI stock index. The block can also be reused on product tiles through `setProduct()`.

## Features

### 1. Variant switcher on PDP

- Entry: `Block/Product/VariantSwitcher.php` (template `product/variant_switcher.phtml`), added to `product.info.main` in `view/frontend/layout/catalog_product_view.xml`
- Config: `product_variants/configuration/enabled` (default `1`), `attribute_code` (`article_group_id`), `short_name_pattern` (`remove_prefix`)
- DB: EAV product attributes `article_group_id` and `variant_name` (varchar, created by legacy `Setup/InstallData.php` / `UpgradeData.php`); index `attribute_id, store_id, value` on `catalog_product_entity_varchar` (`etc/db_schema.xml`, ZJ-434)
- Logic:
  - renders nothing when disabled, no current product, empty group value, or fewer than 2 products in the group
  - group members are found by raw SQL on the attribute's backend table (`Model/ResourceModel/Variants.php`, link field via `MetadataPool`), then loaded as an enabled-only collection with URL rewrites
  - the current product is moved to the first position and flagged `current`; the template shows `variant_name` when set, otherwise the short name
  - image type comes from the `productVariantImageType` DI argument (`category_page_grid`, `etc/di.xml`)
- Gotchas:
  - `setProduct()` (RKL-133) lets the block render for a product other than `current_product`, e.g. on a tile; `getCacheKeyInfo()` keys by product ID and store, lifetime 1 day, identities are `cat_p_<id>` of every group member
  - the collection selects only the attributes in the `attributesToSelect` DI argument of `Services/VariantsDataProvider.php` (MGS-5682 removed `*`); a theme that renders more attributes (e.g. colour swatches) must add them there in `di.xml`, otherwise they come back empty (MIC-1211)
  - the store filter `store_id = 0` is applied only for global attributes; for a store-scoped group attribute, a value set in any store view matches
  - `Helper/Configuration.php` reads every path without scope (default scope only), although `system.xml` shows the fields on website and store level

### 2. Short name calculation

- Entry: `Services/VariantsDataProvider::getShortNames()`, `Services/Utils/StringUtils.php`
- Config: `product_variants/configuration/short_name_pattern`: `full_name`, `remove_prefix`, `remove_suffix`, `remove_prefix_suffix`
- Logic:
  - the longest whole-word prefix/suffix shared by all variant names is stripped; a single-word first name means no common part

### 3. Hide out-of-stock variants (RKL-738)

- Why: customers should not open variants that cannot be bought
- Entry: `Services/VariantsDataProvider::addStockFilter()`
- Config: `product_variants/configuration/include_out_of_stock`, default `1` (filter off)
- Logic:
  - joins `inventory_stock_<stockId>` of the current website on `sku` and keeps `is_salable = 1`

## Known inaccuracies

- `etc/module.xml` sequences `Smile_ElasticsuiteCore`, but no class uses it; `Magento_InventoryCatalog` is used but not sequenced
- `etc/changelog.xml` has module id `MageSuite_MageSuite_ProductVariantsProductTile` and lists only one entry (1.5.2)
- the template echoes name, URL and image URL without escaping
- `Variants::getProductIdsByGroupId()` builds the `catalog_product_entity` name with the adapter's `getTableName()`, which adds no table prefix
- README only links to the Confluence page

## Tests

- `Test/Integration/Block/Product/VariantSwitcherTest.php`: prefix/suffix stripping, no common prefix/suffix, out-of-stock exclusion, no variants, no current product, identities
- `Test/Integration/Services/VariantsDataProviderTest.php`: skips the query when the group value is empty
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-product-variants/Test/Integration/` (run as in `mgs-cli`)
- Tests still use docblock annotations (`@magentoDataFixture`, `@magentoAdminConfigFixture`)
