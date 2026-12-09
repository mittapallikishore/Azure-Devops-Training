# 03 – Sidecar Proxy and Data Plane

## 1. Sidecar pattern
A sidecar is a helper process or container deployed alongside an application workload. In a sidecar-based mesh, the proxy handles network functions while the application focuses on business behavior.

```mermaid
flowchart LR
  subgraph Pod_A[Order Pod]
    OA[Order Application]
    PA[Sidecar Proxy]
    OA <--> PA
  end
  subgraph Pod_B[Payment Pod]
    PB[Sidecar Proxy]
    PB <--> AB[Payment Application]
  end
  PA <--> PB
```

## 2. How traffic moves
1. The application makes a normal network call.
2. Pod networking rules or explicit proxy configuration direct traffic through the sidecar.
3. The proxy applies configured policy.
4. The proxy establishes a connection to the destination proxy or endpoint.
5. The receiving proxy applies inbound policy and forwards the request to the application.

Interception mechanisms vary by platform. In Kubernetes they may use iptables, eBPF, or other networking mechanisms, or explicit application proxy settings.

## 3. Proxy responsibilities
- L4 connection handling and, where supported, L7 protocol-aware routing.
- Load balancing among endpoints.
- TLS origination and termination.
- Retries, timeouts, and connection pools.
- Access control and telemetry.

## 4. Benefits
- Common networking behavior across services.
- Reduced need to embed infrastructure concerns in every application.
- Consistent telemetry and security enforcement.
- Independent evolution of application and networking policy.

## 5. Costs and risks
- Additional CPU and memory per proxy.
- More containers/processes to upgrade and troubleshoot.
- Potential latency and connection-management overhead.
- Misconfiguration can affect many services.
- Debugging may require understanding both application and proxy behavior.

## 6. Sidecar is not the same as a service
A sidecar proxy is infrastructure attached to a workload; it is not normally a business microservice and should not own business data or domain logic.

## 7. Debugging checklist
- Is the application listening on the expected port?
- Is traffic being intercepted as expected?
- Is the proxy ready and healthy?
- Does the proxy have the latest configuration?
- Are inbound and outbound policies compatible?
- Do proxy logs show DNS, TLS, routing, or upstream errors?
