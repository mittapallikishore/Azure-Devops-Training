# 06 – TLS Termination and Security Mechanisms

## 1. TLS termination
TLS termination means the public-facing proxy accepts the client's HTTPS connection and performs the TLS handshake and encryption/decryption. The proxy can then forward the request to an upstream service.

```text
Client -- HTTPS/TLS --> Reverse Proxy -- HTTP or HTTPS --> Backend
```

If the internal hop uses HTTP, it is unencrypted on that network segment. For sensitive production systems, use HTTPS/mTLS or another protected transport between layers according to the threat model.

## 2. Example NGINX TLS server

```nginx
server {
    listen 443 ssl;
    server_name www.example.com;

    ssl_certificate     /etc/nginx/tls/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/private.key;

    location / {
        proxy_pass https://application_pool;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

The upstream name and certificates/trust configuration must be defined correctly. For HTTPS upstreams, configure certificate verification and trusted CA material appropriately; do not disable verification as a shortcut.

## 3. Security mechanisms

### A. Backend isolation
- Keep application instances on private subnets where possible.
- Permit inbound backend traffic only from approved proxy/load-balancer security groups or network ranges.
- Do not expose service ports directly to the public internet unless explicitly required.

### B. Access control
Restrict administrative routes and sensitive endpoints. Example IP allow/deny rules are only one control and should not replace authentication and authorization.

```nginx
location /admin/ {
    allow 10.10.0.0/16;
    deny all;
    proxy_pass http://admin_service;
}
```

### C. Rate limiting
Limit excessive request rates to reduce abuse and protect service capacity.

```nginx
http {
    limit_req_zone $binary_remote_addr zone=api_rate:10m rate=10r/s;

    server {
        location /api/ {
            limit_req zone=api_rate burst=20 nodelay;
            proxy_pass http://api_service;
        }
    }
}
```

Tune rate limits by route, authenticated identity, and business needs. NAT gateways can cause many legitimate users to share one IP, so IP-only limits may be insufficient.

### D. Request-size and timeout controls
Set reasonable request-body limits, header limits, connection limits, and upstream timeouts. Large upload routes may need different policies from ordinary API routes.

### E. Security headers
Headers such as HSTS, `X-Content-Type-Options`, and a carefully designed Content Security Policy can improve browser security. Set them based on the application and verify that they do not break required behavior.

### F. Request filtering and WAF
A reverse proxy can apply simple allow/deny rules. Complex application attack detection is usually better handled by a dedicated WAF and application-level validation. Never assume a proxy makes unsafe input safe.

### G. Forwarded-header trust
Only trust `X-Forwarded-For`, `X-Forwarded-Proto`, and related headers from known proxy hops. Configure trusted proxy ranges in the application framework. Otherwise, clients may forge these values.

### H. Logging and secrets
- Avoid logging passwords, access tokens, payment card data, or sensitive request bodies.
- Restrict log access and retention.
- Rotate certificates and secrets.
- Keep software and configuration patched.
- Alert on unusual 401/403/429/5xx rates and traffic spikes.

## 4. Payment-specific security
- Use a compliant payment provider and follow applicable payment-card requirements.
- Do not cache payment requests or responses in a shared CDN cache.
- Use TLS end to end where required.
- Authenticate and authorize every operation.
- Use idempotency keys for payment creation/retry flows.
- Never log card verification values, credentials, or payment tokens unnecessarily.

## 5. Security summary
A reverse proxy is one layer of defense, not the entire defense. Combine it with network segmentation, secure application code, identity controls, WAF/DDoS services, secret management, patching, and monitoring.
