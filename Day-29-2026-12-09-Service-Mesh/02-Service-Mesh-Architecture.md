# 02 – Service Mesh Architecture

## 1. High-level architecture
A typical Service Mesh has two logical parts:

- **Control plane:** distributes configuration, identity material, and policies to proxies.
- **Data plane:** proxies that handle the actual network traffic to and from workloads.

```mermaid
flowchart TB
    CP[Control Plane]
    CP -->|configuration, policies, certificates| P1[Proxy: Order]
    CP -->|configuration, policies, certificates| P2[Proxy: Payment]
    subgraph Data_Plane[Data Plane]
      O[Order Service] <--> P1
      P1 <--> P2
      P2 <--> PAY[Payment Service]
    end
    P1 --> T[Telemetry Backend]
    P2 --> T
```

This is a logical model. Real implementations differ: proxies may be sidecars, node-level proxies, gateways, or another supported data-plane design.

## 2. Control plane responsibilities
- Accept and validate operator configuration.
- Discover or receive workload and endpoint information.
- Distribute routes, clusters, listeners, and policy configuration.
- Manage workload identity and certificate issuance/rotation where supported.
- Report proxy health and configuration status.

The control plane usually does not sit in the path of every application request. If it becomes temporarily unavailable, already-configured proxies may continue forwarding traffic, depending on the product and configuration.

## 3. Data plane responsibilities
- Accept and forward inbound and outbound connections.
- Apply routing and traffic policies.
- Enforce configured authentication and authorization policies.
- Establish encrypted connections.
- Apply timeout, retry, and connection-pool behavior.
- Produce traffic telemetry.

## 4. Request path
1. Order Service opens a connection to Payment Service.
2. Traffic is intercepted or explicitly sent through the configured proxy path.
3. The source proxy applies outbound policy and selects a destination.
4. The destination proxy receives the connection.
5. The destination proxy enforces inbound policy and forwards traffic to Payment Service.
6. Response traffic returns through the proxy path.
7. Proxies emit telemetry.

## 5. Important distinction
The **control plane configures** the data plane; the **data plane processes** application traffic. Do not confuse the control plane with the API Gateway: a control plane is primarily a management/configuration component, not the normal client-facing API entry point.

## 6. Architecture design questions
- How is traffic intercepted?
- What happens when a proxy is unavailable?
- How are certificates rotated?
- Where are policies authored and reviewed?
- How are telemetry exports secured and retained?
- How will upgrades be rolled out safely?
