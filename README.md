# Power BI E-commerce Data Modeling

A Power BI data-modeling project focused on transforming fragmented e-commerce operational data into a reusable analytical Star Schema and applying regional Row-Level Security (RLS).

## Project Objective

The source dataset contained approximately 25 operational tables with duplicated information, separate yearly order data, inconsistent keys/relationships, and multiple business processes.

The objective was to prepare the data for reliable downstream analysis through structured modeling rather than dashboard development.

## Modeling Flow

```text
Raw Operational Tables
        ↓
Power Query Transformation
        ↓
Fact / Dimension Separation
        ↓
Surrogate Keys
        ↓
Star Schema
        ↓
Relationships + Measures
        ↓
Regional Row-Level Security
```

## What I Built

- Consolidated fragmented customer and product information.
- Appended separate 2025 and 2026 order data.
- Created surrogate keys for core dimensions.
- Removed duplicates and standardized column names and data types.
- Created calculated fields required by the model.
- Separated transactional business processes from descriptive dimensions.
- Unpivoted wide monthly inventory data into a Product × Month structure.
- Split and reshaped campaign SKU information for campaign-product analysis.
- Designed primarily one-to-many relationships with controlled filter direction.
- Implemented region-level Row-Level Security for regional managers.
- Validated calculations, relationships, and resulting numbers during model development.

## Data Model

### Fact Tables

| Table | Purpose |
|---|---|
| `fact_sales` | Order-line sales analysis |
| `fact_order_process` | Order-to-payment/process timing |
| `fact_inventory` | Product-level monthly inventory |
| `fact_campaign_spend` | Campaign spend and engagement |
| `fact_promotinal_coverage` | Campaign-product coverage |
| `fact_sale_target` | Sales target analysis |

### Dimension Tables

- `dim_customer`
- `dim_product`
- `dim_campaign`
- `dim_date`
- `dim_geo`
- `dim_order_flag`

## Key Modeling Decisions

### Star Schema

Business processes were separated into fact tables while reusable descriptive attributes were organized into dimensions. This provides a clearer structure for filtering, grouping, and aggregating data.

### Inventory Reshaping

The source inventory data stored months as separate columns. I unpivoted the monthly columns so time became a row-level attribute:

```text
Product × Month × Inventory Value
```

This structure is more suitable for analytical filtering and aggregation.

### Campaign SKU Reshaping

Campaign SKU information was split and reshaped so the campaign-to-product relationship could be analyzed as row-level data instead of remaining embedded in a source field.

### Surrogate Keys

Surrogate keys were created for core dimensions to provide consistent keys for relationships between dimensions and fact tables.

### Relationship Design

The model primarily uses one-to-many relationships from dimensions to facts. Filter direction was controlled to reduce unnecessary ambiguity in the model.

## Row-Level Security

A `Regional_Access` role was implemented for regional access control.

```text
Logged-in User
      ↓
User Email
      ↓
Security Mapping
      ↓
Assigned Region
      ↓
Region-specific Data
```

The business requirement is that each regional manager can access only the data belonging to their assigned region.

## Core Measures

The model contains four core measures:

- `total_sales`
- `total_orders`
- `active_customers`
- `avg_order_to_pay`

## Validation

The model was validated during development by checking calculations, relationship behavior, and resulting numbers after transformation and model changes.

## Repository Contents

```text
.
├── README.md
├── Data_Modeling_Project.pbit
├── screenshots/
│   ├── 01-raw-data-model.png
│   ├── 02-final-star-schema.png
│   └── 03-regional-rls.png
└── documentation/
    └── data-model-overview.md
```

## Screenshots

### Raw Data Model

![Raw data model](screenshots/01-raw-data-model.png)

### Final Star Schema

![Final Star Schema](screenshots/02-final-star-schema.png)

### Regional RLS

![Regional RLS](screenshots/03-regional-rls.png)

## Tools

**Power BI · Power Query · DAX · Data Modeling · Star Schema · Row-Level Security**
