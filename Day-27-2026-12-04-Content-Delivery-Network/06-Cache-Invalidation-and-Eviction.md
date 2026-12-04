# 06 – Cache Invalidation, Eviction and Stampede Prevention

## 1. Invalidation
Invalidation makes a cached object unusable before its normal freshness lifetime ends. It is needed when content is corrected, removed, compromised or must be replaced immediately.

## 2. Common invalidation methods
- URL/path purge: invalidate a specific path.
- Wildcard/prefix purge: invalidate a group, if provider supports it.
- Tag/surrogate-key purge: invalidate objects associated with a logical tag.
- Full purge: clear a broad cache scope; use cautiously.
- Versioned URL: deploy a new URL, such as `app.a1b2c3.js`, instead of purging the old URL.

Provider APIs and limits differ.

## 3. Versioned assets
A robust deployment pattern:
1. Build assets with content hashes in filenames.
2. Upload new immutable assets.
3. Deploy HTML referencing the new filenames.
4. Keep old assets available during rollout/rollback windows.
5. Use shorter caching for HTML if it references the current release.
6. Purge HTML only if immediate propagation is required.

This avoids depending on broad invalidations for every static asset change.

## 4. Eviction
Eviction removes entries to free cache capacity. Common policies include least recently used (LRU), least frequently used (LFU), size-aware policies and provider-specific algorithms. CDN providers do not necessarily expose or use one simple policy. An entry can be evicted while still fresh.

## 5. Cache stampede / thundering herd
A stampede happens when a popular object expires and many requests simultaneously fetch it from origin. Origin load spikes and can cause timeouts.

Mitigations:
- Request coalescing / collapsed forwarding.
- Stale-while-revalidate where safe and supported.
- Background refresh before expiry.
- TTL jitter to avoid synchronized expiration.
- Prewarming popular content.
- Origin capacity protection and rate controls.

## 6. TTL jitter
If thousands of objects receive the exact same TTL, they may expire together. Adding a small random variation to application-managed cache TTLs can spread refresh load. Do not rely on client-side randomization when the CDN controls TTL; use provider-supported features or design the origin headers accordingly.

## 7. Stale-while-revalidate
Where supported, a stale object can be returned while a background revalidation refreshes it. This improves responsiveness but is suitable only when serving slightly stale data is acceptable. It must not be used casually for balances, permissions, payment or other correctness-sensitive data.

## 8. Stale-if-error
Where supported and permitted, a cache may serve stale content when origin returns certain errors. This can improve resilience for public content. It should not mask critical correctness or security changes.

## 9. Operational invalidation checklist
- Confirm exact hostname, path and variants.
- Determine whether query strings or headers create separate keys.
- Purge the smallest safe scope.
- Check provider job/result status.
- Test through CDN hostname from more than one network/region if relevant.
- Inspect Age/cache-status headers.
- Check browser cache separately.
- Record timestamp, operator, reason and outcome.

## 10. Key takeaway
Invalidation is a deployment and incident-management operation. Prefer immutable versioned assets and targeted purges; broad purges can create a miss storm against the origin.
