# Part 1: Initial Schema Design

## 1. Key entities

- **User** — account/profile, addresses, auth info.
- **Product** — catalog item: title, description, price, category, attributes, stock.
- **Order** — a purchase: customer snapshot, line items, payment, delivery status.
- **Cart** (supporting entity) — transient pre-order state.
- **Inventory** (supporting entity) — stock counts, kept separate from Product for write isolation.

## 2. Model choice

**Document store (MongoDB-style JSON documents)** for Users, Products, and Orders.

Rationale:
- Product attributes vary by category (a shirt has size/color; a laptop has RAM/CPU) — a fixed relational schema would need sparse columns or EAV tables. Documents handle variable attributes natively.
- Orders benefit from embedding line items directly in the order document — one write, one read, no joins, which suits high write throughput.
- Native horizontal sharding and replica sets support "thousands of transactions per second."

A **key-value store (Redis)** is used alongside it for carts and sessions, since that data is ephemeral, keyed by ID, and needs sub-millisecond access.

## 3. Schema

### Users collection

```json
{
  "_id": "usr_9f1a",
  "email": "adim@example.com",
  "passwordHash": "...",
  "name": { "first": "Adim", "last": "..." },
  "addresses": [
    { "id": "addr_1", "line1": "...", "city": "...", "zip": "...", "isDefault": true }
  ],
  "createdAt": "2026-01-10T00:00:00Z",
  "status": "active"
}
```

Indexes: unique index on `email`; index on `status` for account queries.

### Products collection

```json
{
  "_id": "prod_4471",
  "sku": "SKU-4471",
  "title": "Wireless Mouse",
  "description": "Ergonomic wireless mouse with USB receiver",
  "category": ["electronics", "accessories"],
  "price": { "amount": 2499, "currency": "USD" },
  "attributes": { "color": "black", "connectivity": "wireless" },
  "ratingAvg": 4.6,
  "ratingCount": 812,
  "stockQty": 340,
  "searchTokens": ["wireless", "mouse", "ergonomic", "usb"],
  "updatedAt": "2026-06-20T12:00:00Z"
}
```

Indexes:
- Text index on `title`, `description`, `searchTokens` for full-text product search.
- Compound index on `category` + `price.amount` for filtered browse/sort.
- Index on `sku` (unique) for exact lookups.

For heavier search needs (autocomplete, typo-tolerance, faceting), the catalog
is mirrored into **Elasticsearch**, updated via change-stream/CDC from
MongoDB, keeping MongoDB the source of truth and the search engine a derived
read replica.

### Orders collection

```json
{
  "_id": "ord_88213",
  "customer": {
    "userId": "usr_9f1a",
    "name": "Adim S.",
    "email": "adim@example.com",
    "shippingAddress": { "line1": "...", "city": "...", "zip": "..." }
  },
  "items": [
    { "productId": "prod_4471", "sku": "SKU-4471", "title": "Wireless Mouse", "qty": 1, "unitPrice": 2499 }
  ],
  "totals": { "subtotal": 2499, "tax": 200, "shipping": 500, "grandTotal": 3199 },
  "payment": { "method": "card", "status": "captured", "transactionId": "tx_..." },
  "delivery": { "status": "processing", "carrier": null, "trackingNumber": null, "eta": null },
  "createdAt": "2026-07-01T09:00:00Z",
  "updatedAt": "2026-07-01T09:05:00Z"
}
```

Indexes:
- Index on `customer.userId` (order history lookups).
- Index on `delivery.status` (ops dashboards, "what's pending shipment").
- Index on `createdAt` (recent orders, time-range queries).

Design notes:
- Customer info and item details are **embedded/denormalized** into the
  order at creation time, so an order remains an accurate historical record
  even if the user's name or a product's price later changes.
- `stockQty` on Product is decremented via an atomic `$inc` operation at
  order time; a separate **Inventory** collection tracks reservations if
  stronger consistency is needed during flash sales.

## 4. Scalability and consistency

- **Sharding:** Products and Orders are sharded (see Part 2) to support high write volume.
- **Consistency:** Orders require strong consistency on payment/delivery status — writes go through majority write concern so a confirmed order is never lost. Product catalog reads can tolerate eventual consistency (a stale price/description for a few seconds is acceptable).
- **Replication:** Each shard runs as a replica set (1 primary + 2+ secondaries) for read scaling and failover.
