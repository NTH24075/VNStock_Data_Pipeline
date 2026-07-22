# Data Quality Report

## Skew Distribution
- VN30 volume share: 79.9%
- Total volume: 680,369,982

## Cardinality
- Unique ticker_id: 50
- Unique (ticker_id, trade_date): 1500

## Schema Evolution
- Schema change date: 2025-07-01
- Rows with _schema_version=1: 1069
- Rows with _schema_version=2: 461
- foreign_room null (v1 partitions): 1069

## Stream Quality
- Total events: 0
- Late arrivals: 0 (0.0%)
- Duplicate events: 0 (0.0%)

*Generated with seed=42*