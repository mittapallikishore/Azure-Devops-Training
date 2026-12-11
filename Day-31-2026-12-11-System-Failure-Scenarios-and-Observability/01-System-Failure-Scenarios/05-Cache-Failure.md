# 05 – Cache Failure

## 1. What is cache failure?
A cache failure occurs when cached data is unavailable, stale, incorrect, or ineffective. In an E-commerce system, Redis or another cache may store product details, sessions, pricing snapshots, inventory views, or frequently accessed reference data.

## 2. Cache-aside flow
```text
Client -> Product Service -> Cache
                              | hit
                              +------> Return cached value
                              |
                              | miss / error
                              v
                           Database -> Populate cache -> Return
```

## 3. Common failure patterns
- Cache node or cluster unavailable.
- Hit ratio drops due to eviction, key churn, or bad TTL.
- Cache stampede: many requests recompute the same expired/missing key.
- Cache avalanche: many keys expire around the same time.
- Cache penetration: repeated requests for nonexistent keys hit the database.
- Stale or incorrectly invalidated values.
- Network latency between app and cache.

## 4. Cascading impact
If the application falls back to the database for every cache miss, database traffic can surge. The database slows, application requests wait, connection pools fill, and the outage spreads beyond the cache.

## 5. Detection
Monitor hit/miss ratio, command latency, connection errors, evictions, memory usage, keyspace, replication/failover health, hot keys, database read QPS, and fallback rate. A sudden rise in database reads together with cache errors is a strong signal.

## 6. Mitigation
- Decide whether each cached value can safely fall back to the database.
- Apply rate limits and load shedding to protect the database.
- Use request coalescing/single-flight so concurrent misses share one load.
- Add TTL jitter to spread expiration.
- Use short negative caching for suitable not-found results.
- Warm critical keys carefully after restart.
- Serve stale-but-safe data for selected read paths.
- Avoid caching authorization decisions or rapidly changing inventory without explicit correctness rules.

## 7. Cache design considerations
- Cache-aside vs read-through vs write-through/write-behind.
- TTL and invalidation strategy.
- Cache key design and tenant/user isolation.
- Serialization/version compatibility.
- Hot-key mitigation and sharding.
- Memory limits and eviction policy.
- Consistency requirements for price, stock, and permissions.

## 8. Recovery
Restore cache service, verify cluster topology and data population, gradually warm high-value keys, monitor database load, and confirm hit ratio returns without creating another traffic spike. Validate correctness of price and inventory paths.

## 9. Prevention
- Load test cold-cache behavior.
- Bound database fallback concurrency.
- Use TTL jitter and request coalescing.
- Alert on hit-ratio drops and fallback surges.
- Test cache-node failure and failover.
- Define which data may be stale and for how long.

## 10. Interview takeaway
A cache improves performance but can become a dependency and amplify load during failure. Design the fallback path as carefully as the cache-hit path.
