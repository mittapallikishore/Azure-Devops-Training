# 06 – Dashboards, Alerts, SLI, SLO, and Error Budgets

## 1. Dashboard purpose
A dashboard should answer whether customers are affected, which service or dependency is responsible, how severe the issue is, and what action to take. Organize dashboards around user journeys and service ownership rather than collecting unrelated charts.

## 2. Useful dashboard groups
- **Customer journey:** browse, login, cart, checkout, payment, order confirmation.
- **Service RED:** request rate, errors, duration.
- **Infrastructure USE:** utilization, saturation, errors.
- **Dependency health:** database, cache, queue, payment provider.
- **Business health:** successful orders, payment conversion, pending payment count.
- **Regional health:** availability, latency, traffic, replication state.

## 3. Alert quality
A useful alert has:
- Customer or business impact.
- Clear threshold and evaluation window.
- Service/region/environment labels.
- Owner and escalation route.
- Dashboard and runbook links.
- A defined action.

Avoid noisy alerts for transient conditions that self-recover and do not affect users. Use grouping, inhibition, deduplication, and maintenance windows appropriately.

## 4. SLI, SLO, and SLA
- **SLI (Service Level Indicator):** measured service behavior, such as successful request ratio or latency.
- **SLO (Service Level Objective):** internal target for an SLI over a defined window.
- **SLA (Service Level Agreement):** contractual commitment, potentially with remedies if missed.

Example: SLI = proportion of eligible checkout requests completing successfully within 2 seconds; SLO = 99.9% over a rolling 30-day window. Define eligible requests, exclusions, and measurement boundaries precisely.

## 5. Error budget
If an SLO target is 99.9% availability over 30 days, the allowed unavailability fraction is 0.1%. For a continuous 30-day window, that corresponds to about 43.2 minutes. Actual error-budget accounting depends on the SLI definition and measurement window.

Error budgets help balance reliability work and feature delivery. Rapid budget consumption may trigger release restrictions or reliability investment.

## 6. Burn-rate alerting
A burn rate compares the current error rate to the rate that would exhaust the error budget over the SLO window. Multi-window alerts can detect both fast severe incidents and slower sustained degradation. Choose windows and thresholds based on the service's SLO and operational policy.

## 7. Example alert scenarios
- Checkout success ratio falls below objective.
- Payment provider p99 latency exceeds its service threshold.
- Queue oldest-message age exceeds the business processing target.
- Database connection-pool wait time rises sharply.
- Cache hit ratio drops while database read load surges.
- Regional synthetic checkout fails from multiple probes.

## 8. Alert validation
Test alerts with controlled failures, verify notification delivery and ownership, confirm runbook accuracy, and measure false-positive/false-negative behavior. Review alerts after incidents.

## 9. Interview takeaway
SLIs measure customer-visible behavior; SLOs set targets; SLAs are commitments. Error budgets quantify tolerated unreliability and help prioritize engineering work.
