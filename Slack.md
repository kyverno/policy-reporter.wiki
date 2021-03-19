Send new PolicyReport Results with all available information over the Webhook API to Slack.

## Installation and Configuration

Enable Slack by configure your Slack Webhook API under `target.slack.webhook`.

```bash
helm install policy-reporter policy-reporter/policy-reporter --set target.slack.webhook=http://hook.slack -n policy-reporter --create-namespace
```

* Configure `target.slack.minimumPriority` to send only results with the configured minimumPriority or above, empty means all results. (info < warning < error)
* Configure `target.slack.skipExistingOnStartup` to skip all results who already existed before the PolicyReporter started (default: `true`).

```yaml
target:
  slack:
    webhook: ""
    minimumPriority: ""
    skipExistingOnStartup: true
```

## Example

![Slack](https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/slack.png?raw=true)