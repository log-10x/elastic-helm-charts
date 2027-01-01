# Log10x Elastic Helm charts

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Run Filebeat with the [Log10x](https://www.log10x.com/?utm_source=github&utm_medium=readme&utm_campaign=elastic-helm-charts&utm_content=hero) engine built in. It reports what each log pattern costs, filters events and losslessly compacts them before they reach Elasticsearch.

## Install

```console
helm repo add log10x-elastic https://log-10x.github.io/elastic-helm-charts
helm install my-filebeat log10x-elastic/filebeat -f values.yaml
```

A starting `values.yaml`:

```yaml
tenx:
  enabled: true
  kind: "receive"  # Options: report, receive, optimize
  runtimeName: "my-instance"
```

| Mode | Description |
|------|-------------|
| `report` | Read-only observation. Emits cost and usage metrics without modifying the event stream |
| `receive` | Filter mode. Drops events per local or centralized policy |
| `optimize` | Filter and losslessly compact events |

The [samples](samples) directory holds a complete values file for each mode. Replace or delete the `licenseJwt` placeholder before installing.

## Charts

| Chart | Description |
|-------|-------------|
| [filebeat](./charts/filebeat) | Filebeat with the Log10x engine in the same container |
| [logstash](./charts/logstash) | Existing installs. For new ones, use the [sidecar](https://doc.log10x.com/apps/receiver/deploy/). |

For Logstash, run 10x as a `log10x/edge-10x` sidecar on the upstream `elastic/logstash` chart.

## Documentation

- [Receiver deployment](https://doc.log10x.com/apps/receiver/deploy/)
- [Log10x documentation](https://doc.log10x.com)

## License

The charts are licensed under the [Apache License 2.0](LICENSE) and based on the official [Elastic Helm Charts](https://github.com/elastic/helm-charts).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).
