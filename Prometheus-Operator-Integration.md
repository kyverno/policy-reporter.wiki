Policy Reporter includes an optional `monitoring` Sub Charts for integration into the <a href="https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack" target="_blank">Prometheus Operator</a>. This Subcharts provides an `ServiceMonitor` for Policy Reporter's Prometheus Metrics API and 3 different Dashboards for a general overview and detailed information about Policy Validation- and ClusterPolicy Validation Results.

Each Dashboard can be customized via the Helm Chart. It is possible to remove unused charts and tables as well as configure the height of different components.

## Installing Policy Reporter with Monitoring Stack

See [Helm Chart - Monitoring](https://kyverno.github.io/policy-reporter/guide/04-helm-chart-core#monitoring) instruction from the Documentation for details.

## Screenshots

![PolicyReporter Grafana Dashboard](https://github.com/kyverno/policy-reporter/blob/main/docs/images/policy-reports-dashboard.png?raw=true)

![PolicyReporter Details Grafana Dashboard](https://github.com/kyverno/policy-reporter/blob/main/docs/images/policy-details.png?raw=true)

![ClusterPolicyReporter Details Grafana Dashboard](https://github.com/kyverno/policy-reporter/blob/main/docs/images/cluster-policy-details.png?raw=true)
