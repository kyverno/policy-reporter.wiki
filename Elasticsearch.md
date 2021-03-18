Send new PolicyReport Results to Elasticsearch with all available information. You can configure the created index name. Configure a rotation to create a new index on `daily`, `monthly` or `annually` basis or `none` too disable rotation (default `dayli`).

## Installation and Configuration

Enable Elasticsearch by configure your Elasticsearch Instance under `target.elasticsearch.host`.

```bash
helm install policy-reporter policy-reporter/policy-reporter --set target.elasticsearch.host=http://elasticsearch:9200 -n policy-reporter --create-namespace
```

### Additional configurations

* Configure `target.elasticsearch.index` to customize the elasticsearch index. 
* Configure `target.elasticsearch.rotation` is added as suffix to the index. Possible values are `daily`, `monthly`, `annually` and `none`, `dayli` is the default.
* Configure `target.elasticsearch.minimumPriority` to send only results with the configured minimumPriority or above, empty means all results. (info < warning < error)
* Configure `target.elasticsearch.skipExistingOnStartup` to skip all results who already existed before the PolicyReporter started (default: `true`).

```yaml
# values.yaml
target:
  elasticsearch:
    host: ""
    index: "policy-reporter"
    rotation: "daily"
    minimumPriority: ""
    skipExistingOnStartup: true
```

### Screenshot
<kbd>
<img src="https://github.com/fjogeleit/policy-reporter/blob/main/docs/images/elasticsearch.png?raw=true" alt="Elasticsearch">
</kbd>
<br><br>
