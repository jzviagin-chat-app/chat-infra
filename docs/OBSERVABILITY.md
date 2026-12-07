# Observability

Logs, traces and metrics for every pod, viewed in Grafana.

```
pods (stdout) ──► Alloy ──► Loki ──► bucket chat-logs     (7 days)
services (OTLP traces) ──► Alloy :4317/:4318 ──► Tempo ──► bucket chat-traces (3 days)
nodes, pods (+ /metrics of annotated pods) ◄── Prometheus (scrapes every 60 s, local disk, 7 days)
                         Grafana ◄── reads all three (SSH tunnel only)
```

Everything runs on the `ops` node, in the `observability` namespace.

| Component | Address inside the cluster |
|---|---|
| Loki | `http://loki.observability.svc:3100` |
| Tempo | `http://tempo.observability.svc:3200` |
| Prometheus | `http://prometheus-server.observability.svc` |
| Grafana | `http://grafana.observability.svc` |
| **Send traces here** (services) | `alloy.observability.svc:4317` (gRPC) / `:4318` (HTTP) |

## Open Grafana

```bash
ssh -L 3000:localhost:3000 ubuntu@<lb_public_ip> \
  'kubectl -n observability port-forward svc/grafana 3000:80'
```
Then browse to http://localhost:3000 and log in with the admin user/password from your password manager.

If it says `unable to listen on port 3000 ... address already in use`, an old port-forward still runs on the
lb VM. Use another port there (your browser still opens http://localhost:3000):
```bash
ssh -L 3000:localhost:3001 ubuntu@<lb_public_ip> \
  'kubectl -n observability port-forward svc/grafana 3001:80'
```
To stop the old one, on the lb VM: `pgrep -af port-forward`, then `kill <pid>`.

## Useful queries (Explore)

**Loki**
```
{namespace="default"}                              all app pods
{app="auth"}                                       one service
{app="auth"} | json | level="error"                errors only (JSON logs)
{namespace="observability", pod=~"loki.*"}         Loki's own logs
```

**Follow one request by its trace id** (the app sends a `traceparent`; HAProxy logs it in `{…}`)
```
{namespace="haproxy-controller"} |= "<trace id>"    HAProxy's line: status, timings
{app="auth"} | json | trace_id="<trace id>"        auth-service's lines; in Tempo: search the same trace id
```
Reading it: HAProxy line + auth trace → the request reached auth. HAProxy line with `429` / `503` and no
trace → HAProxy answered itself. No HAProxy line → the request never reached the server.
HAProxy's lines hold the client IP, method, URL (may contain a device id), status, timings and the
`traceparent`; never bodies or other headers (so no phone numbers, codes or tokens).

**Prometheus**
```
sum by (node) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))     CPU per node
node_memory_MemAvailable_bytes / 1e9                                free memory (GB)
kube_pod_container_status_restarts_total > 0                        restarting containers

sum by (route) (rate(http_requests_total{app="auth"}[5m]))          requests/s per route
histogram_quantile(0.95, sum by (le, route) (rate(http_request_duration_seconds_bucket{app="auth"}[5m])))
                                                                      p95 latency per route
increase(auth_otp_requests_total[1d])                                OTP requests by outcome, last day
increase(auth_sms_sent_total[1d])                                    SMS sent / failed by provider
increase(auth_refresh_total{outcome="reused"}[1d])                   refresh-token reuse (theft signal)
increase(auth_job_runs_total{result="error"}[1h])                    failing background loops
```
auth-service metrics: `http_requests_total`, `http_request_duration_seconds`, `auth_otp_requests_total`,
`auth_sms_sent_total`, `auth_logins_total`, `auth_refresh_total`, `auth_devices_revoked_total`,
`auth_job_runs_total` (details: auth-service README §6).

**Tempo:** "Search" tab, or click a `trace_id` in a log line. auth-service sends traces: search
`service.name = auth-service` (resource attributes: `service.name`, `k8s.pod.name`, `deployment.environment.name`).

## Logging rules for our services
- One **JSON object per line** on stdout, with `level`, `msg` and, when inside a request, `trace_id`.
  Alloy turns `level` into a label and keeps `trace_id` as metadata linked to Tempo.
- auth-service: log lines inside a request carry `trace_id` (+ `span_id`), so Grafana's Loki → Tempo link works
  for them. Health checks are not traced. Background jobs (cleanup hourly, revoked-devices resync every minute)
  are one trace per round, named `cleanup` / `revoked devices resync`.
- **Never log** OTP codes, tokens, passwords or full phone numbers (mask them: `+97250***1234`).

## Free-tier guards
- Retention: logs 7 days, traces 3 days (Loki/Tempo), plus bucket lifecycle rules (14 / 7 days) as a
  safety net.
- Few object-storage requests: Loki uploads chunks after ~1 h idle / 2 h max; compaction every 2 h;
  Tempo polls the bucket every 15 min. Check monthly request counts in the Oracle console
  (bucket → Metrics) for the first weeks.
- Loki ingestion limit: 4 MB/s per tenant, so a runaway pod can't fill the bucket.
- HAProxy access logs: one short line per request through the ingress (in-cluster probes don't pass it).

## Troubleshooting
```bash
kubectl -n observability get pods -o wide
kubectl -n kube-system get pods | grep helm-install        # Error = chart install failed
kubectl -n kube-system logs job/helm-install-<name> --tail=30
kubectl -n observability logs statefulset/loki --tail=50   # storage errors show here
kubectl -n observability logs statefulset/tempo --tail=50
kubectl -n observability logs deploy/alloy --tail=50
```
Prometheus targets: `kubectl -n observability port-forward svc/prometheus-server 9090:80` on the lb VM, then
Status → Targets, job `kubernetes-pods`.

`AccessDenied` / `SignatureDoesNotMatch` from Loki or Tempo: wrong key, endpoint or region in
`observability-loki.yaml` / `observability-tempo.yaml`, or the observability user's policy.
