# 05 – Load Balancing with a Reverse Proxy

## 1. Definition
Load balancing distributes incoming work across multiple backend instances so one instance does not have to process every request. A reverse proxy can perform this function itself, or it can forward traffic to a separate internal load balancer.

## 2. Why multiple instances?
A service may run several copies to increase capacity and improve resilience. If one instance becomes unhealthy, the traffic-management layer should stop selecting it when health information is available.

```text
             Incoming requests
                    |
                    v
              Load Balancer
              /     |     \
             v      v      v
          App-1   App-2   App-3
```

## 3. Common algorithms
| Algorithm | Behavior | Useful consideration |
|---|---|---|
| Round Robin | Selects instances in sequence | Simple when instances are similar |
| Weighted Round Robin | Gives instances different traffic shares | Useful for unequal capacity |
| Least Connections | Selects the instance with fewer active connections | Useful when request duration varies |
| IP Hash | Maps a client IP consistently to an instance | Affinity can be uneven; NAT users may share IP |
| Least Time / latency-aware | Considers response time and active load | Availability depends on product and configuration |

## 4. NGINX upstream example

```nginx
upstream product_pool {
    server 10.0.2.11:3000;
    server 10.0.2.12:3000;
    server 10.0.2.13:3000;
}

server {
    listen 8080;

    location / {
        proxy_pass http://product_pool;
    }
}
```

NGINX uses round-robin by default for this basic upstream group. Open-source NGINX passive failure handling is not the same as a full active health-check system. Active health checks may require a commercial feature, an external controller, or another load-balancing platform.

## 5. Health and failover
A health check should establish whether an instance is capable of serving useful traffic. A process being alive does not always mean the service is ready. Readiness checks may test essential dependencies, while liveness checks determine whether a process should be restarted.

Consider:
- Health-check endpoint and expected response.
- Check interval and failure threshold.
- Recovery threshold.
- Connection draining during deployment.
- Retry safety, especially for non-idempotent requests.
- Whether a failed request can safely be retried on another instance.

## 6. Reverse proxy vs load balancer
A reverse proxy is an intermediary role. A load balancer is a traffic-distribution role. One product or component can perform both roles, but they are not synonyms. In a layered design, the reverse proxy can route to a separate load balancer, which chooses a healthy instance.

## 7. Scaling
- **Vertical scaling:** add CPU, memory, or network capacity to an instance.
- **Horizontal scaling:** add more service instances.
- Use load tests to determine throughput and bottlenecks.
- Scale each service independently when demand differs.
- Monitor queue depth, latency percentiles, error rate, CPU, memory, and connection saturation.
