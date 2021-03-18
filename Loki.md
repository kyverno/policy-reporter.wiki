Grafana Loki is one of the supported targets for Policy Priorities. Policy Reporter uses the Loki REST API to send new PolicyReport Results directly. It sends beside the Message all available information as labels like Policy Name, Rule, Resource Name, etc. Each events also sends a special label called "source" with the value "policy-reporter". So, its easy fo query all messages from Policy Reporter with the Loki Query `{source="policy-reporter"}`

## Installation and Configuration

Enable Loki by configure your Loki Instance under `target.loki.host`.

```bash
helm install policy-reporter policy-reporter/policy-reporter --set target.loki.host=http://loki:3100 -n policy-reporter --create-namespace
```
or
```yaml
# values.yaml
target:
  loki:
    host: "http://loki:3100"
```

### Additional Configurations

* Configure `target.loki.minimumPriority` to send only results with the configured minimumPriority or above, empty means all results. (info < warning < error)
* Configure `target.loki.skipExistingOnStartup` to skip all results who already existed before the Policy Reporter started (default: `true`).

### Example Configuration

```yaml
# values.yaml
target:
  loki:
    host: ""
    minimumPriority: ""
    skipExistingOnStartup: true
```

### Screenshot

<kbd>
<img src="https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/grafana-loki.png?raw=true" alt="Grafana Loki">
</kbd>
<br><br>
