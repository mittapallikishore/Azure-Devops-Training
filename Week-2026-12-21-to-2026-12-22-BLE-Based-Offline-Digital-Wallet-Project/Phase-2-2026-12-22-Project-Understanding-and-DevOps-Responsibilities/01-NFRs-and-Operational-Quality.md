# NFRs and Operational Quality

**Date:** 22 December 2026 | **Phase 2**

NFRs describe how securely, reliably and efficiently the application must operate.

- **Security:** secure authentication, protected device communication, cryptographic verification, replay/duplicate protection and sensitive storage. DevOps supports least privilege, secret management, HTTPS/TLS, pipeline scanning and infrastructure controls. BLE cryptography belongs to mobile/security engineers.
- **Performance:** responsive discovery/payment transfer and reliable sync after connectivity returns. DevOps monitors API latency/errors, resources, DB health and sync backlog where exposed.
- **Compatibility:** Android/iOS, BLE-capable devices and OS permissions. DevOps provides repeatable builds; QA/mobile teams test device compatibility.
- **Reliability:** local records persist; pending records remain available; inconsistent records are identified. DevOps supports backend availability, backups, restore tests and rollback; mobile persistence belongs to mobile developers.
- **Usability:** clear payment UI, status, balance and recovery guidance. DevOps contributes service availability and diagnostics.

The initial source supplies no numeric latency, availability, load, RPO or RTO targets. Stakeholders must agree measurable values; do not invent them.

Evidence includes dashboards, alerts, vulnerability reports, access reviews, restore-test results, build/test outputs and deployment health checks.
