Policy Reporter includes an optional `monitoring` Sub Charts for integration into the Prometheus Operator. This Subcharts provides an `ServiceMonitor` for Policy Reporter's Prometheus Metrics API and 3 different Dashboards for a general overview and detailed information about Policy Validation - and ClusterPolicy Validation Results.

Each Dashboard can be customized via the Helm Chart. It is possible to remove unused charts and tables as well configure the hight of different components.

## Screenshots

![PolicyReporter Grafana Dashboard](https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/policy-reports-dashboard.png?raw=true)

![PolicyReporter Details Grafana Dashboard](https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/policy-details.png?raw=true)

![ClusterPolicyReporter Details Grafana Dashboard](https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/cluster-policy-details.png?raw=true)
