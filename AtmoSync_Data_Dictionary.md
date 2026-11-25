# AtmoSync Data Dictionary

## 1. Purpose

This document describes the columns in the four core AtmoSync MySQL tables: `Sensor_Data`, `Commodity_Data`, `Market_Prices`, and `Transport_Routes`. It is intended to make the schema easier to understand and to support validation and analytical queries.

> **Data provenance:** The sensor rows are explicitly labelled as simulated, not physical sensor readings. Commodity and transport records also contain example or unverified information. Do not treat these values as confirmed operational shipment data.

## 2. Sensor_Data

Stores container-level environmental telemetry at recorded local timestamps.

| Column | SQL type | Description | Unit / notes |
|---|---|---|---|
| `container_id` | `VARCHAR(20)` | Identifier of the monitored container. | Example IDs: C001–C005. |
| `timestamp_local` | `DATETIME` | Local date and time associated with the reading. | Expected sampling interval: 15 minutes within each container. |
| `temperature_c` | `DECIMAL(6,2)` | Recorded container temperature. | Degrees Celsius (°C). |
| `relative_humidity_pct` | `DECIMAL(6,2)` | Relative humidity reading. | Percent (%). |
| `vibration_g` | `DECIMAL(8,3)` | Recorded vibration magnitude. | g, as represented in the source dataset. |
| `data_status` | `VARCHAR(100)` | Qualifies the provenance/status of the reading. | Current records state “SIMULATED - not physical sensor data”. |

**Suggested logical record key:** (`container_id`, `timestamp_local`). The supplied schema does not declare a primary key or enforce this uniqueness constraint; validate it when loading data.

## 3. Commodity_Data

Contains commodity lot information associated with the example supply-chain scenario.

| Column | SQL type | Description | Unit / notes |
|---|---|---|---|
| `lot_id` | `VARCHAR(20)` | Identifier for a commodity lot. | Example IDs: LOT001–LOT003. |
| `commodity` | `VARCHAR(100)` | Name of the commodity. | Example: Avocado. |
| `variety` | `VARCHAR(200)` | Commodity variety or descriptive variety status. | Some rows state that the variety is not recorded. |
| `quantity` | `DECIMAL(12,2)` | Quantity associated with the lot. | Interpret together with `quantity_unit`. |
| `quantity_unit` | `VARCHAR(20)` | Unit used for the lot quantity. | Example: kg. |
| `harvest_or_packing_date_example` | `DATE` | Example harvest or packing date. | Column name explicitly identifies the date as an example. |
| `storage_type` | `VARCHAR(100)` | Storage method/type recorded for the lot. | Example: Refrigerated. |
| `notes` | `TEXT` | Additional context, caveats, or instructions for the lot. | Review notes before treating records as operational data. |

**Suggested logical record key:** `lot_id`. The supplied schema does not declare a primary key.

## 4. Market_Prices

Stores dated market-price observations with geographic and market context, reported price fields, unit information, and source notes.

| Column | SQL type | Description | Unit / notes |
|---|---|---|---|
| `price_date` | `DATE` | Date associated with the market-price observation. | Calendar date. |
| `country` | `VARCHAR(100)` | Country in which the market observation was recorded. | Example: India. |
| `state` | `VARCHAR(100)` | State associated with the observation. | Geographic context. |
| `district` | `VARCHAR(100)` | District associated with the observation. | Geographic context. |
| `market` | `VARCHAR(200)` | Name of the market or mandi. | Market-level context. |
| `commodity` | `VARCHAR(100)` | Commodity for which the price is reported. | Example: Avocado. |
| `min_price_inr_quintal` | `DECIMAL(12,2)` | Minimum reported price, where available. | INR per quintal; may be NULL. |
| `modal_price_inr_quintal` | `DECIMAL(12,2)` | Modal reported price, where available. | INR per quintal; may be NULL. |
| `max_price_inr_quintal` | `DECIMAL(12,2)` | Maximum reported price, where available. | INR per quintal; may be NULL. |
| `reported_price_inr_quintal` | `DECIMAL(12,2)` | Reported price value retained from the source observation. | INR per quintal. |
| `original_unit` | `VARCHAR(50)` | Unit stated by the original source. | Example: INR/quintal. |
| `modal_price_inr_kg` | `DECIMAL(12,2)` | Modal price expressed per kilogram where supplied/converted. | INR per kg. |
| `coverage_note` | `TEXT` | Describes the scope or limitations of the price observation. | Check whether it is a single-market observation. |
| `source_note` | `TEXT` | Source-specific context and conversion/provenance notes. | Retain when interpreting the price. |

**Suggested candidate key for analysis:** (`price_date`, `country`, `state`, `district`, `market`, `commodity`). Confirm the source's uniqueness rules before enforcing a database constraint.

## 5. Transport_Routes

Contains origin-destination route records and fields intended to hold distance and estimated transport cost.

| Column | SQL type | Description | Unit / notes |
|---|---|---|---|
| `origin_city` | `VARCHAR(100)` | Starting city for the route. | Example: Pune. |
| `destination_city` | `VARCHAR(100)` | Destination city for the route. | Example: Mumbai. |
| `road_distance_km` | `DECIMAL(10,2)` | Road distance for the route. | Kilometres (km); currently NULL in the supplied sample. |
| `estimated_transport_cost_inr` | `DECIMAL(12,2)` | Estimated transport cost for the route. | INR; currently NULL pending verification/quotation. |
| `data_status` | `VARCHAR(100)` | Status of route data verification. | Example: “To be verified”. |
| `notes` | `TEXT` | Additional route caveats or required follow-up. | Obtain verified route distance and refrigerated vehicle quotation. |

**Suggested logical record key:** (`origin_city`, `destination_city`). Confirm whether direction matters and whether multiple service/vehicle options will be stored before enforcing uniqueness.

## 6. Cross-table interpretation and data-quality notes

- The four tables are defined independently in the supplied SQL script; no foreign-key relationships are declared.
- The supplied script does not declare primary keys, `NOT NULL` constraints, or foreign keys. The logical keys above are recommendations for review, not existing constraints.
- Sensor telemetry should be interpreted as simulated data, not measurements from deployed physical sensors.
- Commodity rows include example/placeholder details that require confirmation against actual shipment records.
- Some market minimum, modal, and maximum prices are missing and are represented as SQL `NULL`; do not replace them with zero.
- Route distances and estimated refrigerated transport costs are unverified and currently represented as `NULL`.
- Potential statistical outliers should be flagged for investigation, not automatically treated as errors or deleted.

## 7. Recommended next schema documentation steps

1. Confirm business-approved primary keys and whether route direction is significant.
2. Confirm timestamp timezone semantics for `timestamp_local`.
3. Define accepted ranges and nullability rules with the project team.
4. Add constraints only after validating the source data and agreeing on business rules.
5. Record any schema changes in the SQL script and update this dictionary in the same commit.
