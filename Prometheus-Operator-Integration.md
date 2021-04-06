Policy Reporter includes an optional `monitoring` Sub Charts for integration into the <a href="https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack" target="_blank">Prometheus Operator</a>. This Subcharts provides an `ServiceMonitor` for Policy Reporter's Prometheus Metrics API and 3 different Dashboards for a general overview and detailed information about Policy Validation- and ClusterPolicy Validation Results.

Each Dashboard can be customized via the Helm Chart. It is possible to remove unused charts and tables as well as configure the height of different components.

## Installing Policy Reporter with Monitoring Stack

* Enable the Monitoring by setting `monitoring.enabled` to `true`.
    * Change the `namespace` to your required monitoring namespace by changing `monitoring.namespace` (default: `cattle-dashboards`)
    * With `monitoring.serviceMonitor.labels` you can add additional labels to the `ServiceMonitor`. This helps to match the `serviceMonitorSelector` configuration of your Prometheus resource

```bash
helm install policy-reporter policy-reporter/policy-reporter --set monitoring.enabled=true --set monitoring.namespace=cattle-dashboards -n policy-reporter --create-namespace
```

## Screenshots

![PolicyReporter Grafana Dashboard](https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/policy-reports-dashboard.png?raw=true)

![PolicyReporter Details Grafana Dashboard](https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/policy-details.png?raw=true)

![ClusterPolicyReporter Details Grafana Dashboard](https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/cluster-policy-details.png?raw=true)
