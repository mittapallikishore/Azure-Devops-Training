# System Failure Scenarios

This folder studies six production failure scenarios in one E-commerce system. Each scenario covers what fails, why it fails, the request/data flow, customer impact, detection, mitigation, recovery, prevention, and interview takeaways.

## Scenarios
1. [Region Outage](01-Region-Outage.md)
2. [Queue Backlog](02-Queue-Backlog.md)
3. [Database Issues](03-Database-Issues.md)
4. [Payment Provider Slowdown](04-Payment-Provider-Slowdown.md)
5. [Cache Failure](05-Cache-Failure.md)
6. [Application Server Failure](06-Application-Server-Failure.md)
7. [Cascading Failures and Resilience Patterns](07-Cascading-Failures-and-Resilience.md)
8. [Incident Response and Recovery Runbook](08-Incident-Response-Runbook.md)

## Common analysis framework
For every incident, answer: What failed? What dependency was affected? How did the failure propagate? Which customers and business operations were impacted? Which signals detected it? What immediate mitigation is safe? How is normal service restored? How do we prevent recurrence?
