# Reflection

The biggest challenge in the refactor was reconciling two requirements that
pull in opposite directions: analytics wants wide, denormalized, scan-friendly
data, while the operational system wants small, fast, consistent writes.
Running trend queries directly against the sharded Orders collection would
have meant table (collection) scans competing with live checkout traffic —
unacceptable at "thousands of transactions per second." The fix was to stop
treating this as one schema problem and split it into two systems connected
by CDC: an OLTP store optimized for writes, and a denormalized star-schema
warehouse optimized for reads, kept in sync asynchronously rather than
synchronously.

The high-availability requirement forced a similarly deliberate choice rather
than a blanket setting. Not every collection needs the same consistency
guarantee: order and payment status must survive failover without loss, so
those writes use majority write concern even at some latency cost, while
product browsing can serve from secondaries and tolerate a few seconds of
staleness in exchange for uptime during a partition. Making that trade-off
explicit per collection, instead of picking one CAP stance for the whole
database, was the key design shift between Part 1 and Part 2.

Overall the refactor improved scalability by spreading writes across shards
keyed to avoid hotspots (hashed category for products, hashed customer ID for
orders), improved availability through multi-AZ replica sets and
read-preference tuning, and improved analytical query performance by moving
heavy aggregations off the transactional path entirely — trend queries that
would have taken minutes against live collections instead run against a
warehouse purpose-built for scans, with a near-real-time pre-aggregated layer
covering the gap until the batch pipeline catches up.
