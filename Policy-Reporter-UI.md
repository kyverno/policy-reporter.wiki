## How it works

Policy Reporter UI is an additional application and communicate with Policy Reporter over the optional REST API. By installing the UI along with the Policy Reporter Helm Chart, the REST API will be automatically enabled.

## Installation with Helm

```bash
helm repo add policy-reporter https://fjogeleit.github.io/policy-reporter
helm repo update
```

```bash
helm install policy-reporter policy-reporter/policy-reporter --set ui.enabled=true -n policy-reporter --create-namespace
```

Accessing via Port Forward

```bash
kubectl port-forward service/policy-reporter-ui 8082:8080 -n policy-reporter
```

Open http://localhost:8082/ in your browser.

## Kyverno Plugin

The Kyverno Plugin extend the Policy Reporter UI with a Kyverno specific Dashboard. It provides information about your current policies and related validation results.

### Configuration

The Kyverno Plugin runs as separated microservice with its own Subchart. To enable this subchart set `kyvernoPlugin.enabled` to `true`. This microservice can be used together with the Policy Reporter UI as well as the Monitoring Stack. To enable the Plugin in Policy Reporter UI set `ui.plugins.kyverno` to `true`.

### Install Policy Reporter UI with Kyverno Plugin enabled
 
```bash
helm install policy-reporter policy-reporter/policy-reporter --set kyvernoPlugin.enabled=true --set ui.enabled=true --set ui.plugins.kyverno=true -n policy-reporter --create-namespace
```

Accessing via Port Forward

```bash
kubectl port-forward service/policy-reporter-ui 8082:8080 -n policy-reporter
```

Open http://localhost:8082/ in your browser.

## Customization

The UI Subchart provides its own [`values.yaml`](https://github.com/fjogeleit/policy-reporter/blob/main/charts/policy-reporter/charts/ui/values.yaml) with various possible customization options.

## Screenshots

<kbd>
<img src="https://github.com/fjogeleit/policy-reporter-ui/blob/main/docs/images/dashboard.png?raw=true" alt="Policy Reporter UI - Dashboard">
</kbd>
<br><br>
<kbd>
<img src="https://github.com/fjogeleit/policy-reporter-ui/blob/main/docs/images/policy-report.png?raw=true" alt="Policy Reporter UI - PolicyReport Details">
</kbd>
<br><br>
<kbd>
<img src="https://github.com/fjogeleit/policy-reporter-ui/blob/main/docs/images/cluster-policy-report.png?raw=true" alt="Policy Reporter UI - ClusterPolicyReport Details">
</kbd>
<br><br>
<kbd>
<img src="https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/policy-reporter-ui-log.png?raw=true" alt="Policy Reporter UI - Log">
</kbd>
<br><br>
<img src="https://github.com/fjogeleit/policy-reporter-kyverno-plugin/blob/main/docs/images/dashboard.png?raw=true" alt="Policy Reporter UI - Kyverno Dashboard">
<img src="https://github.com/fjogeleit/policy-reporter-kyverno-plugin/blob/main/docs/images/yaml-view.png?raw=true" alt="Policy Reporter UI - Kyverno YAML View">
<kbd>
<img src="https://github.com/fjogeleit/policy-reporter-kyverno-plugin/blob/main/docs/images/details.png?raw=true" alt="Policy Reporter UI - Kyverno Details Page">
</kbd>