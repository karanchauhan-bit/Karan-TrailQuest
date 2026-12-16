# Monitoring and Observability

## Stack

- kube-prometheus-stack 94.5.0.
- Prometheus Operator.
- Prometheus.
- Grafana.
- Node Exporter.
- Kube State Metrics.
- Application ServiceMonitor.

## Scrape configuration

- Endpoint: /metrics.
- Interval: 15 seconds.
- Timeout: 5 seconds.
- ServiceMonitor release label: monitoring.

## PromQL

Application target availability:

```promql
up{namespace="karan-trailquest"}
```

Request rate:

```promql
sum by (route, method) (
  rate(trailquest_http_requests_total[5m])
)
```

Successful booking requests:

```promql
sum(
  trailquest_http_requests_total{
    route="create_booking",
    status_code="201"
  }
)
```

## Booking panel behavior

No data is expected when no matching booking metric exists.

On 16 December 2026, an actual test booking returned HTTP 201, Prometheus reported one successful booking request, and the Grafana Booking Requests panel displayed 1. The MongoDB record was independently verified.

Prometheus counters do not represent historical MongoDB bookings.

Both application scrape targets were verified as UP.

A genuine new booking metric remains a future verification item.

## Verification

```bash
kubectl get pods -n monitoring
kubectl get servicemonitor -n karan-trailquest
kubectl get hpa -n karan-trailquest
```

Custom dashboards cover application performance and HPA scaling.

Persistent monitoring volumes are not configured.
