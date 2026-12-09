# 06 – Service Discovery and Load Balancing

## 1. Service discovery
Service discovery answers: **Where are the current instances of a service?** Workloads may be rescheduled, scaled, replaced, or assigned new IP addresses. Callers therefore need a stable way to locate available endpoints.

Common approaches:
- Client-side discovery: client queries a registry and selects an endpoint.
- Server-side discovery: client calls a stable address and an intermediary selects an endpoint.
- DNS-based discovery: service names resolve to one or more addresses.
- Platform-native discovery: for example, Kubernetes Services and EndpointSlices.

## 2. How a mesh uses discovery
The mesh control plane can consume platform service and endpoint information and distribute endpoint configuration to proxies. Proxies then select destinations according to configured routing and load-balancing behavior. The exact discovery architecture varies by mesh.

## 3. Load-balancing strategies
- Round Robin: rotate through endpoints.
- Random: select an endpoint randomly.
- Least Request / Least Connections: prefer a less-busy endpoint, depending on implementation.
- Consistent Hashing: keep related keys mapped consistently where configured.
- Locality-aware routing: prefer nearby endpoints or zones.

## 4. Health and outlier handling
A proxy may stop selecting endpoints that fail configured health or outlier criteria. This is not a substitute for application health design. Readiness, liveness, active health checks, passive failure detection, and endpoint removal are related but distinct mechanisms.

## 5. Example
Payment Service has three healthy replicas. The proxy selects among them. If one replica repeatedly returns qualifying failures, configured outlier detection may temporarily eject it from selection.

## 6. Common mistakes
- Assuming service discovery guarantees the application is healthy.
- Confusing Kubernetes Service load balancing with every mesh's proxy-level balancing.
- Ignoring locality, connection reuse, and uneven request duration.
- Using retries that multiply load on already overloaded endpoints.
