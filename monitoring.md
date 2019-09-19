## what

Prometheus metrics include lots of labels to identify what the metric refers to. Unfortunately, many of the Kubernetes metrics report the name of the pod and service that scraped the metric rather than the pod and service the metric refers to.

Fix this so that the metrics refer to the thing being measured rather than the thing doing the measurement.

## why

Things like pod name are what get reported in Alerts and used as labels and aggregation keys for Grafana. Getting an alert from pod prometheus-operator-kube-state-metrics is not helpful; we want the alert to come from the pod with the issue.