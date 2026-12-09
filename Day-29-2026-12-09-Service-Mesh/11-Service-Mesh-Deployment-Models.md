# 11 – Service Mesh Deployment Models

## 1. Sidecar-based model
A proxy is deployed alongside each workload, commonly as an additional container in the same Kubernetes Pod. It provides fine-grained per-workload traffic control, but consumes resources and increases lifecycle complexity.

## 2. Sidecar-less / ambient model
Some meshes offer a model that moves common L4 functionality into node-level or shared proxies and uses waypoint proxies for selected L7 features. This can reduce per-Pod sidecar overhead, but introduces different operational and policy considerations.

## 3. Ingress and egress gateways
- Ingress gateway: controlled entry into the mesh from outside.
- Egress gateway: controlled exit from the mesh to external destinations.

These gateways are not identical to the mesh's internal workload proxies.

## 4. Kubernetes placement concepts
- Namespace or workload enrollment determines which workloads join the mesh.
- Admission webhooks may inject sidecars.
- Node-level components may run as DaemonSets in some architectures.
- Gateways are commonly deployed as Kubernetes workloads behind Services.

## 5. Choosing a model
Evaluate workload count, performance overhead, L7 policy needs, security boundaries, platform support, debugging skill, and upgrade strategy. Confirm current product support before choosing a deployment model.

## 6. Migration approach
1. Inventory services and dependencies.
2. Start with a non-critical namespace.
3. Enroll a small workload set.
4. Validate connectivity and telemetry.
5. Introduce permissive or migration-mode security where supported.
6. Move to stricter mTLS and authorization deliberately.
7. Expand by namespace or service group.
8. Monitor overhead and operational effort.
