# 04 – Control Plane

## 1. Purpose
The control plane is the management layer that turns operator intent into configuration consumed by data-plane proxies. It helps operators define how workloads should communicate without manually configuring every proxy.

## 2. Main functions
### Configuration management
Receives traffic, security, and telemetry policies; validates them; and distributes the resulting configuration.

### Service and endpoint awareness
Uses platform information or service discovery to learn which workloads and endpoints exist and which are eligible to receive traffic.

### Identity and certificates
Depending on the mesh, provisions workload identities and certificates, supports rotation, and distributes trust information.

### Proxy lifecycle and status
Tracks proxy connections, configuration versions, and synchronization or readiness status.

## 3. Configuration flow
```mermaid
sequenceDiagram
  participant Op as Operator
  participant CP as Control Plane
  participant Proxy as Data-plane Proxy
  participant App as Application
  Op->>CP: Apply routing/security policy
  CP->>CP: Validate and build proxy configuration
  CP-->>Proxy: Distribute configuration
  Proxy-->>CP: Acknowledge / report status
  App->>Proxy: Application request
  Proxy->>App: Forward according to policy
```

## 4. Control plane availability
A control-plane outage does not necessarily stop all existing data-plane traffic immediately. Proxies may continue using their last valid configuration. However, new workloads, policy changes, certificate operations, or endpoint updates may be affected. Exact behavior is implementation-specific.

## 5. Operational best practices
- Monitor control-plane health and proxy synchronization.
- Version-control mesh configuration.
- Review policy changes like application code.
- Use staged rollout and rollback procedures.
- Protect control-plane APIs with strong access control.
- Test certificate rotation and control-plane recovery.

## 6. Common troubleshooting
| Symptom | Possible check |
|---|---|
| Proxy has stale routes | Configuration sync status |
| New workload cannot join mesh | Injection/enrollment and identity setup |
| Policy change has no effect | Validation errors and proxy acknowledgement |
| Certificate issue | Trust roots, validity, rotation, workload identity |
| Control plane overloaded | Workload count, update churn, resource capacity |
