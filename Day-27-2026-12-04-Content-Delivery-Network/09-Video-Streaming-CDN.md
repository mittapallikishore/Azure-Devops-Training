# 09 – Video Streaming and Adaptive Bitrate Delivery

## 1. Why video needs CDN
Video consumes substantial bandwidth and generates repeated requests for media segments. Delivering all viewers from one origin can overload network links and storage/application infrastructure. CDN edge caches can distribute popular segments.

## 2. Encoding and packaging
A source video is encoded into one or more renditions at different resolutions/bitrates. A packager creates a manifest/playlist and media segments.

Example renditions might include 360p, 720p and 1080p. Actual bitrates depend on codec, frame rate, content complexity and quality targets.

## 3. HLS and MPEG-DASH
- **HLS:** HTTP Live Streaming, commonly uses playlists and media segments.
- **MPEG-DASH:** Dynamic Adaptive Streaming over HTTP, uses an MPD manifest and segments.

The player reads a manifest and requests segments over HTTP. These objects can be cached by CDN when policy and URL design permit.

## 4. Adaptive Bitrate Streaming (ABR)
The player estimates available throughput, buffer level and device capability, then selects a suitable rendition. If bandwidth falls, it may request lower-bitrate segments; if conditions improve, it may increase quality.

ABR helps reduce rebuffering but does not guarantee uninterrupted playback.

## 5. Typical request path
```text
Player -> CDN -> Manifest
Player -> CDN -> Segment 1
Player -> CDN -> Segment 2
Player -> CDN -> Segment 3
       (cache miss may fetch from origin)
```

## 6. Live versus video on demand
- **VOD:** Segments are usually immutable after publishing and can often have longer TTLs.
- **Live:** New segments appear continuously; manifests update frequently and need shorter freshness or special low-latency handling.

Incorrectly caching a live manifest for too long can make the player request old segments or appear behind live edge.

## 7. Cache considerations
- Cache immutable media segments for long periods when URLs are versioned.
- Use short freshness for changing live manifests.
- Ensure authorization tokens do not accidentally fragment cache or leak access.
- Respect geographic/content licensing restrictions.
- Consider byte hit ratio because video segments are large.
- Purge or version content after corrections.

## 8. Metrics
- Startup time.
- Rebuffer ratio and rebuffer count.
- Average playback bitrate.
- Playback errors.
- Segment download time.
- CDN request and byte hit ratios.
- Origin fetch volume.
- Regional delivery performance.

## 9. Key takeaway
Video CDNs distribute manifests and media segments at scale. ABR is a player behavior; CDN caching is a delivery behavior. Both must be designed together.
