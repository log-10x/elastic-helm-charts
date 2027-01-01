# Filebeat + 10x Helm chart

Runs Filebeat with the Log10x engine in the same container. The engine reports what each log pattern costs, filters events and losslessly compacts them before they reach your output.

## Install

```bash
helm repo add log10x-elastic https://log-10x.github.io/elastic-helm-charts
helm install my-filebeat log10x-elastic/filebeat -f values.yaml
```

A starting `values.yaml`:

```yaml
tenx:
  enabled: true
  kind: "receive"  # Options: report, receive, optimize
  runtimeName: "my-filebeat-instance"
```

By default the chart sends logs to Elasticsearch with the credentials in the `elasticsearch-master-credentials` Secret and the CA certificate in the `elasticsearch-master-certs` Secret.

### Log10x Modes

| Mode | Description |
|------|-------------|
| `report` | Read-only observation. Emits cost and usage metrics without modifying the event stream |
| `receive` | Filter mode. Drops events per local or centralized policy |
| `optimize` | Filter and losslessly compact events |

### Licence

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. See [pricing](https://www.log10x.com/pricing).

To use your own [licence](https://doc.log10x.com/manage/license/), set one of these:

```yaml
# The chart creates the Secret.
tenx:
  licenseJwt: "eyJhbGciOi..."
```

```yaml
# You manage the Secret, and the token stays out of the values file.
tenx:
  licenseSecret: "my-tenx-licence"
  licenseSecretKey: "license-jwt"
```

### Config and symbols from Git

```yaml
tenx:
  gitToken: "YOUR-GIT-TOKEN"   # for private repositories
  config:
    git:
      enabled: true
      url: "https://github.com/YOUR-ORG/YOUR-CONFIG-REPO.git"
      branch: "main"  # Optional
  symbols:
    git:
      enabled: true
      url: "https://github.com/YOUR-ORG/YOUR-SYMBOLS-REPO.git"
      branch: "main"  # Optional
      path: "path/to/symbols"  # Optional
```

### Health checks

The probes restart the container when the engine stops or stalls. An idle node stays healthy. `tenx.healthcheck.stallSeconds` defaults to 60.

`tenx.healthcheck.enabled: false` keeps the Filebeat probes alone.

### Choosing an output

Use any network or file output: Elasticsearch, Logstash, Kafka, Redis or file. The engine reads Filebeat's stdout, so leave `output.console` off while `tenx.enabled` is true.

For local testing without Elasticsearch, use `output.file`:

```yaml
daemonset:
  filebeatConfig:
    filebeat.yml: |
      # ... your inputs ...
      output.file:
        path: "/tmp/filebeat-output"
        filename: filebeat-events
        rotate_every_kb: 10000
```

### DaemonSet and Deployment

The DaemonSet is on by default and collects logs from every node. Set `deployment.enabled: true` for inputs that run once per cluster, such as the `aws` input, and `daemonset.enabled: false` to run the Deployment alone.

### Samples

The [samples](../../samples/) directory holds a values file for each mode. Replace or delete the `licenseJwt` placeholder before installing.

- `filebeat-report.yaml`: metrics only
- `filebeat-receive.yaml`: filter
- `filebeat-optimize.yaml`: filter and losslessly compact

## Configuration

### Log10x Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `tenx.enabled` | Enable Log10x engine | `true` |
| `tenx.variant` | Image tag suffix on `log10x/filebeat-10x:<appVersion>-<variant>`. Use `native`. | `native` |
| `tenx.debug` | Enable debug logging | `false` |
| `tenx.licenseJwt` | Log10x licence JWT (optional). The chart stores it in a Secret. | `""` |
| `tenx.licenseSecret` | Name of an existing Secret holding the licence. Takes precedence over `licenseJwt`. | `""` |
| `tenx.licenseSecretKey` | Key inside the licence Secret | `license-jwt` |
| `tenx.licenseDelivery` | `file` projects the Secret and sets `TENX_LICENSE_FILE`; `env` injects `TENX_LICENSE_KEY` | `file` |
| `tenx.healthcheck.enabled` | Include the engine in the probes | `true` |
| `tenx.healthcheck.stallSeconds` | Seconds without engine CPU use before the probes restart the container | `60` |
| `tenx.healthcheck.readinessFilebeatTest` | Filebeat test the readiness probe runs: `output`, `http` or `none`. `output` cannot test `output.file`; use `http` there. | `output` |
| `tenx.apiKey` | Older name for `licenseJwt`. | `""` |
| `tenx.license` | Older name for `licenseJwt`. | `""` |
| `tenx.kind` | Operation mode: `report`, `receive`, or `optimize` | `receive` |
| `tenx.runtimeName` | Optional name for this runtime instance | `""` |
| `tenx.gitToken` | Git access token for private repositories | `""` |
| `tenx.configFetcherImage.repository` | Git config fetcher image | `log10x/git-config-fetcher` |
| `tenx.configFetcherImage.tag` | Git config fetcher image tag | `1.0.0` |
| `tenx.config.git.enabled` | Enable fetching config from a git repository | `false` |
| `tenx.config.git.url` | Full HTTPS URL of the config git repository | `""` |
| `tenx.config.git.branch` | Branch to pull (optional) | `""` |
| `tenx.config.volume.enabled` | Mount a PVC for config (air-gapped) | `false` |
| `tenx.config.volume.claimName` | PVC claim name for config volume | `""` |
| `tenx.symbols.git.enabled` | Enable fetching symbols from a git repository | `false` |
| `tenx.symbols.git.url` | Full HTTPS URL of the symbols git repository | `""` |
| `tenx.symbols.git.branch` | Branch to pull (optional) | `""` |
| `tenx.symbols.git.path` | Sub-path within repo for symbols (optional) | `""` |
| `tenx.symbols.volume.enabled` | Mount a PVC for symbols (air-gapped) | `false` |
| `tenx.symbols.volume.claimName` | PVC claim name for symbols volume | `""` |

### Filebeat Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `image` | Filebeat Docker image | `log10x/filebeat-10x` |
| `imageTag` | Image tag for both the DaemonSet and the Deployment (defaults to `{appVersion}-{variant}`) | `""` |
| `daemonset.enabled` | Enable DaemonSet deployment | `true` |
| `daemonset.filebeatConfig` | Filebeat configuration for DaemonSet | see values.yaml |
| `daemonset.resources` | Resource requests and limits | see values.yaml |
| `daemonset.tolerations` | Tolerations for DaemonSet | `[]` |
| `daemonset.nodeSelector` | Node selector for DaemonSet | `{}` |
| `daemonset.secretMounts` | Secret mounts (e.g., certificates) | see values.yaml |
| `deployment.enabled` | Enable Deployment (instead of DaemonSet) | `false` |
| `deployment.filebeatConfig` | Filebeat configuration for Deployment | see values.yaml |
| `hostPathRoot` | Root path for persistent data | `/var/lib` |
| `extraContainers` | Extra containers | `""` |
| `extraInitContainers` | Extra init containers | `[]` |
| `priorityClassName` | Priority class name | `""` |
| `updateStrategy` | Update strategy for DaemonSet | `RollingUpdate` |

For the complete list of configuration options, see [values.yaml](./values.yaml).

## Documentation

- [Receiver deployment](https://doc.log10x.com/apps/receiver/deploy/)
- [Log10x documentation](https://doc.log10x.com)

## License

This chart is licensed under the Apache License 2.0 and based on [elastic/helm-charts/filebeat](https://github.com/elastic/helm-charts).
