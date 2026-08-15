# Data Model Overview

## Model Structure

The final model separates reusable descriptive entities from business-process facts.

### Dimensions

- `dim_customer`: customer identity and attributes such as region, account manager, payment terms and contact information.
- `dim_product`: product, brand, category, subcategory and supplier information.
- `dim_date`: shared date attributes for time-based analysis.
- `dim_geo`: city and region attributes.
- `dim_order_flag`: order channel, priority and status attributes.
- `dim_campaign`: campaign metadata, dates, channel and budget.

### Facts

- `fact_sales`: order-line-level sales data.
- `fact_order_process`: order lifecycle dates and order-to-pay duration.
- `fact_inventory`: product-level inventory by month.
- `fact_campaign_spend`: campaign-level spend, impressions and clicks by date.
- `fact_promotinal_coverage`: campaign-to-product coverage.
- `fact_sale_target`: target revenue by period.

## Main Transformations

1. Merge fragmented source information into analytical dimensions.
2. Append the separate yearly order tables.
3. Remove duplicates where dimension uniqueness is required.
4. Standardize names and data types.
5. Create surrogate keys.
6. Unpivot wide inventory month columns.
7. Split/reshape campaign SKU information.
8. Separate facts from dimensions.
9. Establish model relationships.
10. Add regional RLS.
11. Validate calculations and model behavior.

## Relationship Principle

The model primarily follows the dimensional pattern:

`Dimension (1) → Fact (*)`

This allows dimensions to filter the related facts while keeping filter propagation controlled.

The model also contains specific bidirectional date relationships; these should be treated as deliberate model-specific configurations rather than claiming that every relationship is single-direction.

## Security Principle

The `Regional_Access` role uses the logged-in user's identity and a security mapping to restrict access by region. The intended flow is:

`User → Email → Region → Related customer/fact data`

## Measures

The model contains:

- `total_sales`
- `total_orders`
- `active_customers`
- `avg_order_to_pay`

## Scope

This repository represents a data-modeling project. It does not claim dashboard development or advanced DAX beyond the measures actually present in the model.
