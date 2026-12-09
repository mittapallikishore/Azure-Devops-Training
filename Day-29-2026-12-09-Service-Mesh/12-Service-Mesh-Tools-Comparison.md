# 12 – Istio, Linkerd, Consul and Envoy

## 1. Istio
Istio is a service mesh platform with traffic management, security, and telemetry capabilities. It commonly uses Envoy as a data-plane proxy and offers sidecar and ambient deployment options. It has a broad feature set and therefore requires thoughtful operational design.

Official documentation: https://istio.io/

## 2. Linkerd
Linkerd is a Kubernetes-focused service mesh emphasizing a streamlined operational experience, workload security, and observability. Its architecture and proxy implementation differ from Istio.

Official documentation: https://linkerd.io/

## 3. Consul
HashiCorp Consul provides service networking capabilities including service discovery and service mesh features. It can be relevant in Kubernetes and non-Kubernetes environments.

Official documentation: https://developer.hashicorp.com/consul

## 4. Envoy
Envoy is a high-performance proxy, not by itself a complete control-plane service mesh product. It is widely used as a data-plane proxy and can be managed by Istio or other control planes.

Official documentation: https://www.envoyproxy.io/

## 5. Comparison

| Technology | Main role | Notes |
|---|---|---|
| Istio | Service Mesh platform | Broad traffic, security, and telemetry features |
| Linkerd | Service Mesh platform | Kubernetes-oriented, streamlined approach |
| Consul | Service networking platform | Discovery and mesh capabilities |
| Envoy | Proxy / data plane | Often paired with a control plane |

## 6. Selection criteria
Compare supported platforms, security model, L4/L7 capabilities, resource overhead, ease of operations, observability integrations, multi-cluster support, upgrade process, community and vendor support, and team expertise.

Do not select a product solely by feature count. Run a proof of concept using realistic traffic and failure scenarios.
