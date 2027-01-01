# Logstash + 10x Helm chart

Runs Logstash as a StatefulSet with the Log10x engine as an optional sidecar. The engine reports what each log pattern costs, filters events and losslessly compacts them.

For new installs, run 10x as a sidecar on the upstream `elastic/logstash` chart: [Receiver deployment guide](https://doc.log10x.com/apps/receiver/deploy/). This chart serves existing installs.

## Install

```bash
helm repo add log10x-elastic https://log-10x.github.io/elastic-helm-charts
helm install my-logstash log10x-elastic/logstash -f values.yaml
```

A starting `values.yaml`:

```yaml
tenx:
  enabled: true
  kind: "receive"  # Options: report, receive, optimize
  runtimeName: "my-logstash-instance"
```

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

### How events reach the engine and come back

Logstash and the sidecar exchange events over two TCP sockets inside the pod:

```
Logstash `tenx-ingest` pipeline ──► sidecar :5046 ──► 10x Receiver
                                                            │
Logstash `tenx-destinations` pipeline ◄────────────────── :5045
```

The chart writes both pipelines and the `pipelines.yml` that points at them. Fill in three values:

- `tenx.pipeline.ingestInput`: your sources
- `tenx.pipeline.ingestFilter`: your enrichment, so each event is enriched once
- `tenx.pipeline.destinationOutput`: your destinations

To write the pipelines by hand, set `tenx.pipeline.managed: false` and supply `logstashPipeline` and `logstashConfig`. Any key you set there wins over the chart's.

### Ports

The sidecar listens on 5046 and writes back to 5045. The stock Logstash image uses 5044, so keep `tenx.inputPort` on a different port.

Set the ports with `tenx.inputPort` and `tenx.outputPort`. With a git or volume config, set the same port in both places.

### Health checks

| Probe | Fails when |
|-------|------------|
| `startupProbe` | The engine is still waiting for Logstash to start. |
| `readinessProbe` | The engine is not listening on `tenx.inputPort`. |
| `livenessProbe` | The engine has stopped or stalled. |

The pod is Ready once the engine has loaded its licence and config and is listening. An idle Logstash stays healthy.

### Log10x Modes

| Mode | Description |
|------|-------------|
| `report` | Read-only observation. Emits cost and usage metrics without modifying the event stream |
| `receive` | Filter mode. Drops events per local or centralized policy |
| `optimize` | Filter and losslessly compact events |

## Configuration

### Log10x Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `tenx.enabled` | Enable Log10x sidecar container | `false` |
| `tenx.image.repository` | Log10x container image repository | `log10x/pipeline-10x` |
| `tenx.image.tag` | Log10x container image tag (defaults to the chart appVersion) | `""` |
| `tenx.licenseJwt` | Licence JWT. The chart puts it in a Secret | `""` |
| `tenx.licenseSecret` | Name of an existing Secret holding the token. Wins over `licenseJwt` | `""` |
| `tenx.licenseSecretKey` | Key inside that Secret | `license-jwt` |
| `tenx.licenseDelivery` | `file` (`TENX_LICENSE_FILE`) or `env` (`TENX_LICENSE_KEY`) | `file` |
| `tenx.apiKey` | Older name for `licenseJwt` | `""` |
| `tenx.inputPort` | Port the sidecar listens on for events from Logstash | `5046` |
| `tenx.outputPort` | Port of the Logstash `tcp` input the sidecar writes back to | `5045` |
| `tenx.outputHost` | Host of that `tcp` input | `127.0.0.1` |
| `tenx.inputMessageField` | Field in each event holding the log line | `message` |
| `tenx.outputEncodeType` | Return wire format: `delimited` or `json` | `delimited` |
| `tenx.waitForLogstash.enabled` | Wait for `outputPort` to bind before launching the engine | `true` |
| `tenx.waitForLogstash.timeoutSeconds` | How long to wait before launching anyway | `300` |
| `tenx.healthcheck.enabled` | Add the three sidecar probes | `true` |
| `tenx.healthcheck.stallSeconds` | Seconds without engine CPU use before the liveness probe restarts the container | `60` |
| `tenx.healthcheck.startupGraceSeconds` | Seconds added to `waitForLogstash.timeoutSeconds` for the engine to start | `600` |
| `tenx.healthcheck.startupProbe` | Startup probe timings. `failureThreshold` is derived when left empty | see values.yaml |
| `tenx.healthcheck.readinessProbe` | Readiness probe timings | see values.yaml |
| `tenx.healthcheck.livenessProbe` | Liveness probe timings | see values.yaml |
| `tenx.pipeline.managed` | Render the two Logstash pipelines and `pipelines.yml` | `true` |
| `tenx.pipeline.ingestInput` | `input { }` body of the ingest pipeline | `beats` on 5044 |
| `tenx.pipeline.ingestFilter` | `filter { }` body of the ingest pipeline | adds `tag` |
| `tenx.pipeline.destinationOutput` | `output { }` body of the destinations pipeline | `stdout` |
| `tenx.kind` | Operation mode: `report`, `receive`, or `optimize` | `receive` |
| `tenx.runtimeName` | Optional name for this runtime instance | `""` |
| `tenx.resources` | Resource limits for Log10x sidecar | see values.yaml |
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

### Logstash Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicas` | Number of Logstash replicas | `1` |
| `image` | Logstash Docker image | `docker.elastic.co/logstash/logstash` |
| `imageTag` | Logstash Docker image tag | `8.5.1` |
| `logstashConfig` | Logstash configuration files | `{}` |
| `logstashPipeline` | Logstash pipeline configuration | `{}` |
| `logstashJavaOpts` | Java options for Logstash | `-Xmx1g -Xms1g` |
| `resources` | Resource requests and limits | see values.yaml |
| `persistence.enabled` | Enable persistent storage | `false` |
| `volumeClaimTemplate` | PVC template for StatefulSet | see values.yaml |
| `extraEnvs` | Extra environment variables | `[]` |
| `extraVolumes` | Extra volumes | `[]` |
| `extraVolumeMounts` | Extra volume mounts | `[]` |
| `extraContainers` | Extra containers | `[]` |
| `extraInitContainers` | Extra init containers | `[]` |
| `service` | Service configuration | `{}` |
| `ingress` | Ingress configuration | see values.yaml |
| `nodeSelector` | Node selector for pod scheduling | `{}` |
| `tolerations` | Tolerations for pod scheduling | `[]` |
| `affinity` | Affinity rules | see values.yaml |

For the complete list of configuration options, see [values.yaml](./values.yaml).

## Usage Notes

- Match the JVM heap size in `logstashJavaOpts` to your resource limits
- Configuration files can be set via ConfigMap using `logstashConfig`
- When overriding `logstash.yml`, always include `http.host: 0.0.0.0` for probes to work

## Documentation

- [Receiver deployment](https://doc.log10x.com/apps/receiver/deploy/)
- [Log10x documentation](https://doc.log10x.com)

## License

This chart is licensed under the Apache License 2.0 and based on [elastic/helm-charts/logstash](https://github.com/elastic/helm-charts).
