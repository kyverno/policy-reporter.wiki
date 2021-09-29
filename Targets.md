Policy Reporter supports different targets to send new PolicyReport Results too. You can configure as many targets as you want.

Currently supported are:
* [Grafana Loki](https://grafana.com/oss/loki/)
* [Elasticsearch](https://www.elastic.co/elasticsearch)
* [Discord](https://discord.com/)
* [Slack](https://slack.com/)
* [MS Teams](https://www.microsoft.com/microsoft-teams/)
* [Yandex](https://cloud.yandex.com/en/)
* [Policy Reporter UI](https://github.com/kyverno/policy-reporter/wiki/Policy-Reporter-UI)

## Policy Priorities

By default PolicyReports have no priority for Results. So every passed rule validation will be processed as notice, a failed validation is processed as `warning`. To customize this behavior you can configure a mapping from policies to fail priority. This makes it possible to send a rule violation as `debug`, `info`, `warning`, `critical` or `error`.

A special mapping key __default__ is supported. The __default__ configuration can be used to set another global default priority instead of `warning`.

### Configuration

To use custom Policy Priorities you have to enable them by setting `policyPriorities.enabled` to `true`. This creates a `Role` and `RoleBinding` for the Policy Reporter ServiceAccount with permissions to read and watch ConfigMaps in the ReleaseNamespace. The permissions are needed because the mapping `ConfigMap` is accessed via the Kubernetes API instead of mounting into the pod. This enables Policy Reporter to update the mapping at runtime. No new deployment is needed to use an updated configuration.

### Managed with Helm

Configure `mapping` under `policyPriorities` with a mapping of __Policyname__ and __Priority__ pairs, like below.

```yaml
# values.yaml
policyPriorities:
  enabled: true
  mapping:
    default: info
    require-ns-labels: critical
```

### Self managed ConfigMap

Create a ConfigMap in your ReleaseNamespace with the name `policy-reporter-priorities`. Configure each priority as entry with the __Policyname__ as key and the __Priority__ as value.

#### Enable Policy Priorities

```bash
helm install policy-reporter policy-reporter/policy-reporter --set policyPriorities.enabled=true -n policy-reporter --create-namespace
```
or 

```yaml
# values.yaml
policyPriorities:
  enabled: true
```

#### Create the ConfigMap
```bash
kubectl create configmap policy-reporter-priorities --from-literal check-label-app=warning --from-literal require-ns-labels=warning -n policy-reporter
```
or
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: policy-reporter-priorities
  namespace: policy-reporter
data:
  default: debug
  check-label-app: warning
  require-ns-labels: warning
```

## Screenshots

### Loki
<kbd>
<img src="https://github.com/kyverno/policy-reporter/blob/main/docs/images/grafana-loki.png?raw=true" alt="Grafana Loki">
</kbd>
<br><br>

### Elasticsearch
<kbd>
<img src="https://github.com/kyverno/policy-reporter/blob/main/docs/images/elasticsearch.png?raw=true" alt="Elasticsearch">
</kbd>
<br><br>

### Slack
<kbd>
<img src="https://github.com/kyverno/policy-reporter/blob/main/docs/images/slack.png?raw=true" alt="Slack">
</kbd>
<br><br>

### Discord
<kbd>
<img src="https://github.com/kyverno/policy-reporter/blob/main/docs/images/discord.png?raw=true" alt="Discord">
</kbd>
<br><br>

### MS Teams
<kbd>
<img src="https://github.com/kyverno/policy-reporter/blob/main/docs/images/ms-teams.png?raw=true" alt="MS Teams">
</kbd>
<br><br>

### Policy Reporter UI
<kbd>
<img src="https://github.com/kyverno/policy-reporter/blob/main/docs/images/policy-reporter-ui-log.png?raw=true" alt="Policy Reporter UI">
</kbd>
<br><br>
