# Part 2: Refactored Schema for Analytics + High Availability

## New requirements

1. **Analytics** — large-scale queries over product trends and sales data.
2. **High availability** — the system must tolerate node/network failures at scale (availability + partition tolerance, per CAP).

## Strategy: sharding + replication + denormalization (CQRS split)

Rather than one strategy in isolation, the refactor combines all three,
because they solve different problems:

- **Sharding** solves write/read throughput at scale.
- **Replication** solves availability and fault tolerance.
- **Denormalization / CQRS** solves analytical query performance without
  hammering the operational database.

### 1. Sharding

- **Products:** sharded on `category` (hashed) so browse/search traffic for
  a given category lands on a predictable subset of shards, avoiding hotspots
  from a single trending SKU.
- **Orders:** sharded on a hashed `customer.userId` so a user's order history
  stays co-located (fast "my orders" queries) while write load is spread
  evenly across shards (hashing avoids the monotonically-increasing-key
  hotspot that a shard key like `createdAt` would create).
- Each shard is itself a **replica set**, so sharding and replication are
  orthogonal and combined.

### 2. Replication for high availability

- Every shard = 1 primary + 2 secondaries, spread across availability zones/regions.
- Write concern `majority` on Orders (payment/delivery status) ensures a
  committed order survives a primary failover — this is the CP-leaning part
  of the system.
- Read preference `secondaryPreferred` for product browsing and search —
  this is the AP-leaning part: catalog reads stay available during a
  partition even if a given secondary is slightly stale.
- This is a deliberate **per-collection CAP trade-off** rather than one
  global setting: Orders favor consistency, Products/browse favor
  availability.

### 3. Denormalization for analytics (CQRS)

Running analytical aggregations (trends, sales rollups) directly against the
sharded operational collections would compete with live traffic for the same
disks/index cache. Instead:

- **Change Data Capture (CDC)** streams every Order/Product write (via
  MongoDB change streams → Kafka) into a separate **analytics store**
  (columnar warehouse: Redshift/BigQuery/ClickHouse).
- The operational schema stays normalized-ish (embedded but transactional);
  the analytics schema is fully **denormalized into a star schema**:

```
fact_sales
  order_id, product_id, customer_id, qty, unit_price, revenue,
  order_date, delivery_status, category, region

dim_product
  product_id, title, category, brand, launch_date

dim_customer
  customer_id, signup_cohort, region

dim_date
  date_id, day, week, month, quarter, year
```

- Additionally, a **pre-aggregated MongoDB collection** (`daily_product_stats`)
  is maintained for near-real-time dashboards that don't need the full
  warehouse:

```json
{
  "_id": "prod_4471_2026-07-03",
  "productId": "prod_4471",
  "date": "2026-07-03",
  "unitsSold": 412,
  "revenue": 1029588,
  "views": 15230
}
```

  This collection is updated by a stream processor (e.g., Kafka Streams/
  Flink) consuming the same CDC feed — sub-minute freshness, cheap to query,
  no impact on the OLTP cluster.

### Resulting architecture

```
Client → App servers → MongoDB (sharded, replicated)
                              │  (change streams)
                              ▼
                        Kafka topic
                          │        │
                          ▼        ▼
              Stream processor   Batch ETL
                   │                │
                   ▼                ▼
        daily_product_stats   Analytics warehouse
        (Mongo, near-real-time)  (star schema, deep analysis)
```

## Trade-offs

| Concern | Choice | Trade-off accepted |
|---|---|---|
| Order writes | Majority write concern | Slightly higher write latency for guaranteed durability |
| Catalog reads | Secondary reads, eventual consistency | Occasional stale price/stock shown for lower latency + availability |
| Analytics | Separate denormalized store, async CDC | Analytics data lags operational data by seconds–minutes; never queries against live OLTP load |
| Storage | Duplicated data (operational + warehouse + pre-agg) | Higher storage cost for query performance and isolation |
