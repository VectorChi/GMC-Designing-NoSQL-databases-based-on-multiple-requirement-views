# E-Commerce NoSQL Database Design

A two-part schema design exercise: an initial document-based design for an
e-commerce platform, then a refactor to meet analytics and high-availability
requirements.

## Contents

- [`part1-initial-design.md`](./part1-initial-design.md) — entities, model choice, schema, indexes, scalability/consistency notes.
- [`part2-refactored-design.md`](./part2-refactored-design.md) — sharding, replication, denormalization, and a CQRS-style analytics pipeline.
- [`reflection.md`](./reflection.md) — 200–300 word reflection on the refactor.

## Stack choice

- **Operational store:** MongoDB (document model) for products, users, and orders — flexible schema, native horizontal sharding, secondary/text indexes.
- **Cache/session layer:** Redis (key-value) for cart state and session tokens.
- **Search:** Elasticsearch/Atlas Search for full-text product search.
- **Analytics store (Part 2):** column-oriented warehouse (e.g., Redshift/BigQuery/ClickHouse) fed by CDC, plus pre-aggregated MongoDB collections for real-time dashboards.
