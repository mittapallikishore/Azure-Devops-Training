# 10 – CDN Security: TLS, WAF, DDoS and Rate Limiting

## 1. Security position
A CDN can be a security enforcement layer in front of an origin. It is not a substitute for secure application code, identity management, authorization, secrets handling or database controls.

## 2. TLS termination
Client TLS commonly terminates at the CDN edge. The CDN decrypts the HTTP request to apply routing, cache and security policy. Configure valid certificates, modern TLS settings and automatic renewal where available.

## 3. CDN-to-origin TLS
Use HTTPS from CDN to origin where supported. Validate the origin certificate and hostname. Avoid insecure modes that encrypt only the client-to-CDN leg while leaving the origin connection unprotected.

## 4. WAF
A Web Application Firewall inspects HTTP requests and applies rules to detect or block malicious patterns. Capabilities may include managed rule sets, SQL injection and cross-site scripting detection, custom rules, bot controls and rate-based rules. False positives require tuning and monitoring.

## 5. DDoS mitigation
Distributed denial-of-service attacks attempt to exhaust bandwidth, connection capacity or application resources. CDN providers may absorb network-layer floods and offer HTTP-layer controls. Protection scope, thresholds and service tiers differ.

## 6. Rate limiting
Rate limiting restricts request volume by dimensions such as IP, token, path or identity. IP-only controls can affect users behind NAT or proxies; distributed attackers can rotate addresses. Combine edge limits with application-level quotas and identity-aware controls.

## 7. Origin shielding
Restrict direct origin access so attackers cannot bypass CDN WAF and rate controls. Use firewall rules, private links, authenticated origin requests and monitored allowlists where appropriate. Maintain provider IP ranges.

## 8. Cache poisoning
Cache poisoning occurs when an attacker manipulates request inputs that influence the origin response but are absent from the cache key. The resulting malicious or incorrect response can be stored and served to other users.

Mitigations:
- Normalize and validate request inputs.
- Include response-affecting parameters in the cache key.
- Reject ambiguous host/header combinations.
- Avoid caching untrusted personalized responses.
- Test cache behavior with security cases.

## 9. Cache deception
Cache deception can occur when URL patterns cause private dynamic content to be treated as a static cacheable resource. Use explicit route policies, origin content types and strict cache rules; do not rely only on filename extensions.

## 10. Sensitive response protection
For private user data, use appropriate directives such as `Cache-Control: private, no-store` where storage is not allowed. Ensure shared caches cannot mix identities. A CDN cache key is not a replacement for authorization.

## 11. Signed URLs and cookies
Signed URLs/cookies can grant time-limited access to protected content. Validate signature, expiry, scope and key rotation. Decide whether token values belong in cache key or are validated separately under provider's secure model; never assume identical signed requests are safe to share.

## 12. Security checklist
- Enforce HTTPS.
- Validate CDN-to-origin TLS.
- Restrict origin reachability.
- Enable and tune WAF.
- Configure rate and bot controls.
- Define private/public cache routes explicitly.
- Protect purge and configuration credentials.
- Log and alert on anomalies.
- Test cache poisoning/deception cases.
- Review access controls and key rotation.

## 13. Key takeaway
A CDN can reduce attack exposure and filter traffic, but secure origin configuration and correct application authorization remain essential.
