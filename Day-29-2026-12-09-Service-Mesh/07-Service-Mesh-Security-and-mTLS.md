# 07 – Service Mesh Security and mTLS

## 1. Why internal security matters
A private network is not automatically trusted. Workloads can be compromised, misconfigured, or reached by unintended callers. Service-to-service communication should authenticate workload identity and protect data in transit.

## 2. TLS vs mTLS
- TLS: the client validates the server certificate; client authentication may be handled separately.
- Mutual TLS (mTLS): both sides present and validate certificates, establishing authenticated encrypted communication.

## 3. Typical mTLS flow
1. Workload A connects to Workload B through the proxy path.
2. Proxies present certificates representing workload identities.
3. Each side validates the peer certificate against trusted roots and identity rules.
4. A secure encrypted channel is established.
5. Authorization policy determines whether the authenticated identity may perform the requested communication.

```mermaid
sequenceDiagram
  participant A as Proxy A
  participant B as Proxy B
  A->>B: ClientHello
  B-->>A: Server certificate + proof
  A->>B: Client certificate + proof
  Note over A,B: Both validate peer identity and trust
  A<->>B: Encrypted application traffic
```

## 4. Authentication vs authorization
- Authentication: Who is the workload?
- Authorization: Is that workload allowed to communicate with this service or operation?

mTLS alone does not decide whether a caller is allowed to perform a business action. Define authorization policies and retain application-level user authorization where required.

## 5. Workload identity
A workload identity is a verifiable identity assigned to a running service instance. Mesh implementations may use SPIFFE-compatible identities or their own identity model. Certificates should be short-lived and rotated automatically where possible.

## 6. Security best practices
- Prefer strict mTLS after validating compatibility and migration readiness.
- Use least-privilege authorization policies.
- Protect certificate authorities and trust roots.
- Rotate certificates and test expiry behavior.
- Avoid broad allow-all policies.
- Audit policy changes.
- Do not put secrets in plain-text manifests or source control.
- Keep application-level authorization for user and business permissions.

## 7. Troubleshooting mTLS
Check trust roots, certificate expiry, identity names, namespace/workload selectors, destination port, protocol detection, and whether both workloads are enrolled in the mesh. Review proxy logs and control-plane certificate status.
