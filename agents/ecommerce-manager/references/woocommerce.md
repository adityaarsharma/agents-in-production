# WooCommerce

## Listing fields
- Types: simple, grouped, external or affiliate, variable. Virtual and downloadable are options. Each variation can have its own price, SKU and stock. [1]
- Name, description, short description, regular and sale price, cost of goods, SKU, stock, categories (the default one if none is picked), tags, images, weight and dimensions, attributes. [2] [4]
- No title or description length limit is given. A theme or marketplace feed may set one: ask.

## Product export (CSV)
Products, All Products, Export; pick columns, types and categories, and custom meta if wanted. With 3 or more attributes, variation names may leave out attribute values. [3] Columns include ID, type, SKU, name, published, descriptions, prices, tax status, stock, weight and dimensions, categories, tags, shipping class, images, parent, upsells, cross-sells, attributes. [4]

## Connector
WooCommerce's own MCP, a developer preview that may change. Needs the WordPress MCP Adapter plugin and a WordPress Application Password. It can find, create, change and delete products, and find orders, change their status and add notes: each change waits for a yes. Orders hold customer details. [5]

## Sources, read 2026-12-08
1. https://woocommerce.com/document/managing-products/
2. https://woocommerce.com/document/managing-products/add-product/
3. https://woocommerce.com/document/product-csv-importer-exporter/
4. https://github.com/woocommerce/woocommerce/wiki/Product-CSV-Import-Schema
5. https://developer.woocommerce.com/docs/features/mcp/
