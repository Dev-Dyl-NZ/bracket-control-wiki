# Performance monitoring and triage

Open **Performance & Diagnostics** in the Operations Dashboard. All durations use milliseconds unless the metric explicitly says otherwise.

| Measurement | Meaning |
| --- | --- |
| Internal API | Time to response headers on the direct path to the app’s basic API health check. |
| Public API | Time to response headers for the same basic health check through the public endpoint. |
| Public frontend | Time to response headers for the app HTML. Browser loading and rendering use a separate browser trace. |
| Public operational health | Time to response headers on the protected check covering the database, workers and Discord. |
| Application processing | Elapsed application time for the operational health handler. API percentiles and server error rate use completed API responses excluding health and monitoring routes. |
| Database | Time to acquire a pool connection, time spent running the health queries, pool usage and waits, and the count of queries taking at least 250 ms. |
| Discord | Gateway heartbeat and reconnect attempts, and bot REST response timings and HTTP 429 counts. |
| Connector | Local connector process state and active HA connection count. The count covers the connector and can remain healthy while an origin is unavailable. |
| Network | DNS, TCP and TLS time where a new connection exposes those phases. TTFB measures through response headers. Total HTTP time includes body consumption. |

**Unavailable** means the measurement is absent or unsupported. A zero can be meaningful, including zero 5xx responses in a sampled window. Reused connections do not have another DNS, TCP or TLS setup. A failed request may have a time to failure and no completed total. Legacy public probe timings preserve their original definitions, including older time-to-failure values.

## Triage a slowdown

1. Compare timestamps and statuses for internal and public API readings. If the internal API is healthy and public routes slow down, compare cold and reused connections, DNS, TCP and TLS timings, address family, and edge and connector evidence. Treat a running connector service as a process status.
2. If the internal API also slows down, check API p95 and p99, HTTP 5xx, the event loop and host pressure. Review worker heartbeats, queue deadlines and deployment timing.
3. Compare database acquisition with health query time. Pool waits point to connection contention. Slow query counts and database logs help narrow the query and lock investigation.
4. Compare Discord REST errors and 429s with Gateway heartbeat and reconnect activity. These can fail independently. Preserve existing retry and authorization controls.
5. If basic public and internal checks work but the protected check fails, verify monitoring credentials and timeout evidence. A valid protected health response with a degraded dependency still calls for investigating that dependency.
6. Record timestamps, path labels, vantage point, status and warning or critical crossings. Keep raw requests, logs, credentials and identifiers in authorised systems.

The page shows threshold crossings immediately. The maintenance agent looks for the same classification in at least three of the last four five-minute probe intervals and checks the latest observation. Network latency classification uses an absolute threshold, a recent healthy baseline when enough samples exist, and corroborating path or connection timings. Existing availability and security checks are evaluated independently.

Use the existing owner-controlled release path. Follow the [production deployment guide](production-deployment.md) and review the [application performance evidence and verification](https://github.com/Dev-Dyl-NZ/Bracket-App/blob/main/docs/PERFORMANCE.md) after the coordinated release.

## Read deployment progress

The Deployments page shows App and Ops progress separately. Check the candidate revision, phase and reason code before retrying. Waiting for App means the controller is protecting the release order while the App candidate clears its checks. Waiting for CI or an artifact asks for the exact candidate workflow result. A busy release lock asks for a later check after the other host operation finishes. A failure or recovery reconciliation flag calls for reviewing the protected host journal and current deployment receipt before any restart.

The phase durations measure completed controller operations. Use the workflow jobs to inspect queue time, CI, packaging and publication. A stalled release needs investigation. A superseded candidate yields to the current one.

A stale Performance sample is labelled after 15 minutes. It remains available for historical diagnosis. Compare equivalent measurement windows and vantage points before judging latency improvements.

See the [performance and deployment closeout](https://github.com/Dev-Dyl-NZ/Bracket-App/blob/main/docs/PERFORMANCE-CLOSEOUT.md) for baseline and verification evidence.
