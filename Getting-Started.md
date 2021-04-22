## Installation with Helm

Policy Reporter provides a [Helm Chart](https://github.com/fjogeleit/policy-reporter/tree/main/charts/policy-reporter) and related [Helm Chart Repository](https://fjogeleit.github.io/policy-reporter). The basic installation provides a Prometheus Metrics Endpoint.

To add optional features like the Policy Reporter UI, Monitoring Stack for [Prometheus Operator](https://github.com/prometheus-operator/kube-prometheus) or Notifications to Grafana Loki, Elasticsearch, Discord or Slack have a look to the Helm Chart [`values.yaml`](https://github.com/fjogeleit/policy-reporter/blob/main/charts/policy-reporter/values.yaml) and [Subcharts](https://github.com/fjogeleit/policy-reporter/tree/main/charts/policy-reporter/charts)

### Add the Helm Repository

```bash
helm repo add policy-reporter https://fjogeleit.github.io/policy-reporter
helm repo update
```

### Basic Installation

* Prometheus Metrics Service Endpoint: `http://policy-reporter:2112/metrics`

```bash
helm install policy-reporter policy-reporter/policy-reporter -n policy-reporter --create-namespace
```

#### Change CRD Version

* Upcoming Versions of Kyverno will use the new CRD Version `v1alpha2` (current and default version is `v1alpha1`)
* You can use the Helm Value `crdVersion` to change the used version.

```bash
helm install policy-reporter policy-reporter/policy-reporter --set crdVersion=v1alpha2 -n policy-reporter --create-namespace
```

### Installation including the Policy Reporter UI

* Policy Reporter UI Service Endpoint:  `http://policy-reporter-ui:8080`

```bash
helm install policy-reporter policy-reporter/policy-reporter --set ui.enabled=true -n policy-reporter --create-namespace
```

Accessing via Port Forward

```bash
kubectl port-forward service/policy-reporter-ui 8082:8080 -n policy-reporter
```

Open http://localhost:8082/ in your browser.

### Installation including the Monitoring Stack

* ServiceMonitor for Prometheus
* 3 preconfigured ConfigMaps with Grafana Dashboards

```bash
helm install policy-reporter policy-reporter/policy-reporter --set monitoring.enabled=true -n policy-reporter --create-namespace
```

### Installation including Notifcations to Grafana Loki

* Send new PolicyReport Results to Grafana Loki

```bash
helm install policy-reporter policy-reporter/policy-reporter --set target.loki.host=http://loki:3100 -n policy-reporter --create-namespace
```
