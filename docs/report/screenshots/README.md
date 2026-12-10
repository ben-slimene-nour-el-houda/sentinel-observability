# Dashboard screenshots (4 December 2026)

Captured in **Demo mode** at `1440 px` width during a live `paymentFailure` rehearsal (`feat/dashboard-demo`):

- **Fault injected** (`paymentFailure = 100%`): `16:54:40 UTC`
- **Detected** (`payment`, low-volume error rule): `16:56:07 UTC` (`+86 s`)
- **Approved** (`operator:yesmine-rehearsal`): `16:58:13 UTC`
- **Fix applied** (`paymentFailure = off`): `16:58:32 UTC` (`+19 s`)
- **Recovered** (error rate back to normal): window ending `16:59:30 UTC` (`+57 s`)

The AI reports in these captures show the offline fallback because Groq's daily token quota was exhausted (`HTTP 429`). This rehearsal run is marked `invalid` in MongoDB `experiments` (excluded from evaluation scoring).

| Step | Page | Screenshot |
|---|---|---|
| 1 | Overview during the fault | [01-overview-fault.png](01-overview-fault.png) |
| 2 | Incident story waiting for operator approval | [02-incident-waiting-for-operator.png](02-incident-waiting-for-operator.png) |
| 3 | Incident story after approval and recovery | [03-incident-recovered.png](03-incident-recovered.png) |
| 4 | Services view (`payment` selected) | [04-services-payment.png](04-services-payment.png) |
| 5 | Dependency graph (*What if `payment` fails?*) | [05-dependency-graph-what-if-payment.png](05-dependency-graph-what-if-payment.png) |
| 6 | Overview after rollback and recovery | [06-overview-after.png](06-overview-after.png) |
