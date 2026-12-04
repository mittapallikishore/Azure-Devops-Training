# 13 – Practical NGINX and CDN HTTP Header Lab

## 1. Lab objective
Configure an origin web server to emit cache headers for static assets and prevent caching of private API responses. Inspect origin responses, then repeat tests through an actual CDN hostname after configuring a provider.

## 2. Example file structure
```text
website/
  index.html
  css/style.css
  js/app.js
  images/logo.png
```

## 3. NGINX origin configuration
Example server block:
```nginx
server {
    listen 80;
    server_name example.com;
    root /usr/share/nginx/html;

    location /images/ {
        expires 30d;
        add_header Cache-Control "public, max-age=2592000" always;
    }

    location /css/ {
        expires 7d;
        add_header Cache-Control "public, max-age=604800" always;
    }

    location /js/ {
        expires 7d;
        add_header Cache-Control "public, max-age=604800" always;
    }

    location /api/private/ {
        add_header Cache-Control "private, no-store" always;
        proxy_pass http://backend;
    }
}
```
Adapt upstream, paths, HTTPS and headers to the actual environment. NGINX `expires` can itself add/adjust Expires and Cache-Control behavior; avoid duplicate/conflicting directives. Validate with `nginx -t`.

## 4. Validate configuration
On a Linux host/container:
```bash
nginx -t
nginx -s reload
```
On Windows PowerShell, use the appropriate NGINX executable path and service/container management method. Do not assume `nginx` is in PATH.

## 5. Inspect origin headers
PowerShell:
```powershell
curl.exe -I https://origin.example.com/images/logo.png
curl.exe -I https://origin.example.com/css/style.css
curl.exe -I https://origin.example.com/api/private/profile
```
Check status, Content-Type, Cache-Control, Expires, ETag and Last-Modified. Origin response does not prove CDN cache HIT.

## 6. Inspect CDN response
After configuring a real distribution and DNS:
```powershell
curl.exe -I https://cdn.example.com/images/logo.png
curl.exe -I https://cdn.example.com/images/logo.png
```
Look for provider-specific cache status and Age headers. Examples include `X-Cache`, `CF-Cache-Status` or other provider-specific fields. A first request is not guaranteed to MISS; an object may already be cached.

## 7. Conditional request test
If origin returns ETag:
```powershell
curl.exe -I -H 'If-None-Match: "asset-abc123"' https://origin.example.com/images/logo.png
```
A 304 is possible only if the validator matches and origin supports conditional requests.

## 8. Test plan
| Test | Expected observation |
|---|---|
| Public image | Cacheable response under configured policy |
| Hashed JS | Long freshness lifetime if immutable/versioned |
| Private API | private/no-store; no shared public cache |
| Repeated CDN request | May become HIT if policy and cache state allow |
| Purged asset | Re-fetch or updated object after purge propagation |
| Origin unavailable | Cached object may still serve if policy allows; uncached object may fail |

## 9. Troubleshooting
- Check DNS points to CDN endpoint.
- Confirm request uses CDN hostname.
- Confirm route/behavior matches path.
- Inspect origin and edge response headers.
- Check cookies, authorization and query strings.
- Check CDN cache policy does not override origin unexpectedly.
- Check origin firewall permits CDN connections.
- Confirm TLS certificate names and chain.
- Review CDN logs and origin access logs.

## 10. Evidence to capture
Save configuration, `nginx -t` output, origin header output, CDN header output for repeated requests, invalidation result, and a short explanation of HIT/MISS/BYPASS. Redact tokens, cookies, authorization values, private hostnames and secrets.

## 11. Lab completion criteria
The learner can explain the difference between origin and edge behavior, show safe public/private policies, interpret relevant headers and identify why a request did or did not hit cache.
