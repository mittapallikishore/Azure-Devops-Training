# 08 – Incident Response and Recovery Runbook

## 1. Purpose
Provide a repeatable approach for investigating an E-commerce production incident without making the situation worse.

## 2. Incident lifecycle
1. Detect through alert, support report, or synthetic check.
2. Acknowledge and assign an incident lead.
3. Assess severity, affected regions, services, and customer journeys.
4. Stabilize the system and protect customer data.
5. Investigate using metrics, traces, and logs.
6. Recover service using a tested mitigation.
7. Validate business workflows and reconcile uncertain transactions.
8. Communicate status and close the incident.
9. Complete a blameless post-incident review and track actions.

## 3. First five-minute checklist
- Confirm the alert is real and identify its time window.
- Check customer-facing availability, latency, and error rate.
- Identify affected region, service, dependency, and deployment changes.
- Check whether impact is increasing.
- Avoid repeated restarts, blind retries, unreviewed failovers, or destructive data changes.
- Start an incident timeline and preserve relevant logs/traces.

## 4. Scenario quick guide

| Scenario | First signals | Safe first response |
|---|---|---|
| Region outage | Regional availability, synthetic failures | Verify alternate region readiness and data state |
| Queue backlog | Oldest message age, consumer lag | Find blocked consumer/dependency; scale safely |
| Database issue | Query latency, pool wait, locks | Identify bottleneck; protect database from more load |
| Payment slowdown | Provider p99, timeout, unknown payments | Circuit-break; preserve pending state; reconcile |
| Cache failure | Hit ratio, cache errors, DB QPS | Protect database fallback path |
| App server failure | 5xx, readiness, CPU/memory/restarts | Remove unhealthy instances; preserve remaining capacity |

## 5. Customer and business validation
Do not close an incident merely because infrastructure dashboards turn green. Validate:
- Product browse and search.
- Login/session.
- Cart read/write.
- Inventory availability and reservation.
- Checkout and order creation.
- Payment authorization/capture status.
- Order confirmation and notification.
- Background fulfilment and shipment events.

## 6. Post-incident review
Document:
- Customer/business impact and time window.
- Detection method and time to acknowledge.
- Root cause and contributing conditions.
- Failure propagation path.
- What worked and what delayed recovery.
- Data reconciliation performed.
- Preventive actions with owner and due date.
- Alert/runbook/test improvements.

Keep the review blameless and focus on system conditions and actionable improvements.

## 7. Key metrics
- MTTD: mean time to detect.
- MTTA: mean time to acknowledge.
- MTTR: mean time to restore/resolve (define the organization's exact convention).
- Error-budget consumption.
- Customer-impact duration and affected transaction count.
