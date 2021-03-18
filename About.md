## Policy Reporter

Policy Reporter is build on top of the [Policy Report Proposal](https://github.com/kubernetes-sigs/wg-policy-prototypes/blob/master/policy-report/README.md). Its main purpose is to provide APIs about the current state of your Policies like Prometheus Metrics and REST APIs. It also supports different targets to send Notifications for new PolicyReportResults too. Possible targets are Grafana Loki, Elasticsearch, Discord and Slack.

## Policy Reporter UI

[Policy Reporter UI](https://github.com/fjogeleit/policy-reporter-ui) is a graphical Interface AddOn to show the current state of PolicyReports in Charts and Tables.

### Screenshots

<img src="https://github.com/fjogeleit/policy-reporter-ui/blob/main/docs/images/dashboard.png?raw=true" style="border: 1px solid #000" alt="Policy Reporter UI - Dashboard">

<img src="https://github.com/fjogeleit/policy-reporter-ui/blob/main/docs/images/policy-report.png?raw=true" style="border: 1px solid #000" alt="Policy Reporter UI - PolicyReport Details">

<img src="https://github.com/fjogeleit/policy-reporter-ui/blob/main/docs/images/cluster-policy-report.png?raw=true" style="border: 1px solid #000" alt="Policy Reporter UI - ClusterPolicyReport Details">
