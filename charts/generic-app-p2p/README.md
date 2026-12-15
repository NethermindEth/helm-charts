# generic-app-p2p

![Version: 2.3.0](https://img.shields.io/badge/Version-2.3.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square)

A Helm chart for Kubernetes generic apps (P2P)

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| 0xDones |  |  |

## Usage

Check `values.deploy.yaml` for example configuration options.

### Name Override

Always use the `nameOverride` to set the name of the resources.

```yaml
nameOverride: "my-app"
```

### Init Containers or Sidecars

The default `initContainers` includes a discovery `init` container that resolves
the node's external IP and P2P NodePort into `/shared/env` (when `p2p.enabled`
is true). It runs `/scripts/init.sh`, built from `initScript` plus
`extraInitScript`. Use `extraInitScript` for small shell snippets on the kubectl
image with only `/scripts` and `/shared` mounted.

To add more init containers, extend the `initContainers` list (include the
chart's `init` entry if you still need discovery — Helm replaces lists). Use
this when you need another image, extra volume mounts, or work after
`/shared/env` exists.

For scripts that should run in those extra containers—not inside discovery
`init`—set `extraCustomInitScripts`. Each map key is a filename under
`/scripts/` (for example `/scripts/custom.sh`). Point the container `command`
at that path. Sidecar containers use `extraContainers`.

```yaml
# Runs on the discovery init container (kubectl), after initScript
extraInitScript: |
  echo "discovery finished"

# Separate files for other init containers
extraCustomInitScripts:
  custom.sh: |
    . /shared/env
    echo "EXTERNAL_NODE_IP=${EXTERNAL_NODE_IP}" >> /data/node.env
    echo "EXTERNAL_NODE_PORT=${EXTERNAL_NODE_PORT}" >> /data/node.env

initContainers:
  - name: init
    image: bitnamilegacy/kubectl:1.32
    command: ["sh", "-c", "/scripts/init.sh"]
    volumeMounts:
      - name: scripts
        mountPath: /scripts
      - name: shared
        mountPath: /shared
    env:
      - name: NODE_NAME
        valueFrom:
          fieldRef:
            fieldPath: spec.nodeName
      - name: POD_NAME
        valueFrom:
          fieldRef:
            fieldPath: metadata.name
  - name: prepare-config
    image: busybox
    command: ["sh", "-c", "/scripts/custom.sh"]
    volumeMounts:
      - name: scripts
        mountPath: /scripts
      - name: shared
        mountPath: /shared
        readOnly: true
      - name: data
        mountPath: /data

extraContainers:
  - name: my-sidecar
    image: "busybox"
    imagePullPolicy: IfNotPresent
    ports:
      - name: http
        containerPort: 80
        protocol: TCP
```

### Container and Service Ports

This will create both service and container ports configuration.

- The `p2p.port` will be added to the container ports regardless of the `p2p.enabled` value.
- The p2p service will only be created if `p2p.enabled` is set to `true`.
- If `p2p.enabled: false`, the `rbac` roles won't be created. For this reason, `initScript` will be skipped.

```yaml
service:
  ports:
    - name: http
      port: 8080
      protocol: TCP
    - name: metrics
      port: 9090
      protocol: TCP

p2p:
  enabled: true
  port: 30300
  serviceType: NodePort

extraInitScript: |
  # The following values are available:
  echo "export my_node_ip=${EXTERNAL_NODE_IP}" >> /shared/env
  echo "export my_node_port=${EXTERNAL_NODE_PORT}" >> /shared/env
  echo "export my_replica_index=${REPLICA_INDEX}" >> /shared/env
  # When the app starts, the file `/shared/env` will be sourced automatically.

command:
  - echo "$my_node_ip" # will print the node ip
```

### Ingress

```yaml
ingress:
  enabled: true
  className: "kong"
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
  hosts:
    - host: chart-example.local
      paths:
        - path: /
          pathType: ImplementationSpecific
          # -- Port name as defined in the service.ports section
          portName: http
  tls:
    - secretName: chart-example-local-tls
      hosts:
        - chart-example.local
```

### Application Configuration

#### Environment Variables

There are different ways to expose environment variables to the application inside the container.

This is the most simple way to set environment variables. No further configuration is needed. A ConfigMap will be created named `{{ .Release.Name }}-env-cm`.

```yaml
config:
  VAR_1: value1
  VAR_2: value2
```

This uses the container `env` field to set environment variables. Ref: [Kubernetes Docs](https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/)

```yaml
env:
  - name: MY_ENV_VAR
    value: my-env-var-value
  - name: SECRET
    valueFrom:
      secretKeyRef:
        key: SECRET
        name: secret-name
```

### Config Files

Mounting a ConfigMap as a file is useful when the application expects a configuration file.

```yaml
configMaps:
  - name: example-app-config
    data:
      config.yaml: |
        db_host: localhost
        db_user: db_user
  - name: example-app-single-file
    data:
      config.json: |
        {
          "key": "value"
        }

volumes:
  - name: example-app-config
    configMap:
      name: example-app-config
  - name: example-app-single-file
    configMap:
      name: example-app-single-file

volumeMounts:
  # Mounting a ConfigMap as a directory
  - name: example-app-config
    mountPath: /etc/config
    readOnly: true
  # Mounting a single file from a ConfigMap
  - name: example-app-single-file
    mountPath: /etc/single-file/config.json
    subPath: config.json
    readOnly: true
```

### Sts Persistence

```yaml
persistence:
  enabled: true
  storageClassName: ""
  mountPath: /data
  accessModes:
    - ReadWriteOnce
  size: 50Gi
```

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| HTTPRoute.annotations | object | `{}` |  |
| HTTPRoute.enabled | bool | `false` |  |
| HTTPRoute.hostnames | list | `[]` |  |
| HTTPRoute.parentRefs | list | `[]` |  |
| HTTPRoute.rules | list | `[]` |  |
| TCPRoutes.annotations | object | `{}` |  |
| TCPRoutes.routes | object | `{}` |  |
| affinity | object | `{}` |  |
| antiAffinityPreset | string | `""` |  |
| args | list | `[]` |  |
| command | list | `[]` | Command and args for the container |
| config | object | `{}` | config is the most straightforward way to set environment variables for your application, the key/value configmap will be mounted as envs. No need to do any extra configuration. |
| configMaps | list | `[]` | Extra ConfigMaps, they need to be configured using volumes and volumeMounts |
| env | list | `[]` | This is for setting container environment variables: https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/ |
| envFrom | list | `[]` | envFrom configuration |
| extraContainers | list | `[]` | Sidecar containers |
| extraInitScript | string | `"exit 0\n"` | extraInitScript for running additional after the initScript commands |
| extraCustomInitScripts | object | `{}` | Extra script files mounted at `/scripts/<filename>` for other init containers. Unlike extraInitScript, these do not run inside the chart's discovery init. |
| fullnameOverride | string | `""` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"alpine"` |  |
| image.tag | string | `"latest"` |  |
| imagePullSecrets | list | `[]` |  |
| ingress | object | `{"annotations":{},"className":"","enabled":false,"hosts":[{"host":"chart-example.local","paths":[{"path":"/","pathType":"ImplementationSpecific","portName":"http"}]}],"tls":[]}` | For now all traffic is routed to the `http` port |
| ingress.hosts[0].paths[0].portName | string | `"http"` | Port name as defined in the service.ports section |
| initContainerResources | object | `{"limits":{"memory":"128Mi"},"requests":{"cpu":"50m","memory":"64Mi"}}` | Default resources for init containers that do not set their own `resources`. Set to `{}` to leave init containers without resources. |
| initContainerSecurityContext.allowPrivilegeEscalation | bool | `false` |  |
| initContainerSecurityContext.capabilities.drop[0] | string | `"ALL"` |  |
| initContainerSecurityContext.readOnlyRootFilesystem | bool | `true` |  |
| initContainerSecurityContext.runAsGroup | int | `1000` |  |
| initContainerSecurityContext.runAsNonRoot | bool | `true` |  |
| initContainerSecurityContext.runAsUser | int | `1000` |  |
| initContainers | list | `[{"command":["sh","-c","/scripts/init.sh"],"env":[{"name":"NODE_NAME","valueFrom":{"fieldRef":{"fieldPath":"spec.nodeName"}}},{"name":"POD_NAME","valueFrom":{"fieldRef":{"fieldPath":"metadata.name"}}}],"image":"bitnamilegacy/kubectl:1.32","name":"init","volumeMounts":[{"mountPath":"/scripts","name":"scripts"},{"mountPath":"/shared","name":"shared"}]}]` | Init containers |
| initScript | string | `"#!/usr/bin/env bash\necho \"Starting init script for pod ${POD_NAME}...\"\ntouch /shared/env\n\necho \"Getting external node ip and port...\"\nEXTERNAL_NODE_IP=$(kubectl get node $NODE_NAME -o jsonpath='{.status.addresses[?(@.type==\"ExternalIP\")].address}')\nEXTERNAL_NODE_PORT=$(kubectl get services -l \"pod=${POD_NAME},type=p2p\" -o jsonpath='{.items[0].spec.ports[0].nodePort}')\n\nREPLICA_INDEX=$(echo $POD_NAME | awk -F'-' '{print $NF}')\n\necho \"REPLICA_INDEX=${REPLICA_INDEX}\"\necho \"EXTERNAL_NODE_IP=${EXTERNAL_NODE_IP}\"\necho \"EXTERNAL_NODE_PORT=${EXTERNAL_NODE_PORT}\"\n\necho \"export REPLICA_INDEX=${REPLICA_INDEX}\" >> /shared/env\necho \"export EXTERNAL_NODE_IP=${EXTERNAL_NODE_IP}\" >> /shared/env\necho \"export EXTERNAL_NODE_PORT=${EXTERNAL_NODE_PORT}\" >> /shared/env\n"` | InitScript for the pod (Used to get external node ip and port) |
| livenessProbe | string | `nil` |  |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| p2p.enabled | bool | `false` |  |
| p2p.port | int | `30300` |  |
| p2p.serviceType | string | `"NodePort"` |  |
| persistence | object | `{"accessModes":["ReadWriteOnce"],"annotations":{},"enabled":false,"mountPath":"/data","size":"10Gi","storageClassName":""}` | Enable PVC for StatefulSet |
| podAnnotations | object | `{}` |  |
| podDisruptionBudget | object | `{"enabled":false,"minAvailable":1}` | PodDisruptionBudget configuration |
| podDisruptionBudget.enabled | bool | `false` | If true, create a PodDisruptionBudget |
| podDisruptionBudget.minAvailable | int | `1` | Minimum number/percentage of pods that must remain available |
| podLabels | object | `{}` |  |
| podResources | object | `{}` |  |
| podSecurityContext.fsGroup | int | `1000` |  |
| podSecurityContext.runAsGroup | int | `1000` |  |
| podSecurityContext.runAsNonRoot | bool | `true` |  |
| podSecurityContext.runAsUser | int | `1000` |  |
| podSecurityContext.seccompProfile.type | string | `"RuntimeDefault"` |  |
| readinessProbe | string | `nil` |  |
| replicaCount | int | `1` |  |
| resources | object | `{}` |  |
| securityContext.allowPrivilegeEscalation | bool | `false` |  |
| securityContext.capabilities.drop[0] | string | `"ALL"` |  |
| securityContext.readOnlyRootFilesystem | bool | `true` |  |
| securityContext.runAsGroup | int | `1000` |  |
| securityContext.runAsNonRoot | bool | `true` |  |
| securityContext.runAsUser | int | `1000` |  |
| securityContext.seccompProfile.type | string | `"RuntimeDefault"` |  |
| service.ports[0].name | string | `"http"` |  |
| service.ports[0].port | int | `8080` |  |
| service.ports[0].protocol | string | `"TCP"` |  |
| service.type | string | `"ClusterIP"` |  |
| serviceAccount.annotations | object | `{}` |  |
| serviceAccount.automount | bool | `true` |  |
| serviceAccount.create | bool | `true` |  |
| serviceAccount.name | string | `""` |  |
| serviceMonitor.annotations | object | `{}` | Additional ServiceMonitor annotations |
| serviceMonitor.enabled | bool | `false` | If true, a ServiceMonitor CRD is created for a prometheus operator. https://github.com/coreos/prometheus-operator |
| serviceMonitor.interval | string | `"1m"` | ServiceMonitor scrape interval |
| serviceMonitor.labels | object | `{}` | Additional ServiceMonitor labels |
| serviceMonitor.metricRelabelings | list | `[]` | ServiceMonitor metricRelabelings |
| serviceMonitor.namespace | string | `nil` | Alternative namespace for ServiceMonitor |
| serviceMonitor.path | string | `"/metrics"` | Path to scrape |
| serviceMonitor.port | string | `"metrics"` | Port name |
| serviceMonitor.relabelings | list | `[]` | ServiceMonitor relabelings |
| serviceMonitor.scheme | string | `"http"` | ServiceMonitor scheme |
| serviceMonitor.scrapeTimeout | string | `"30s"` | ServiceMonitor scrape timeout |
| serviceMonitor.tlsConfig | object | `{}` | ServiceMonitor TLS configuration |
| startupProbe | string | `nil` |  |
| tolerations | list | `[]` |  |
| topologySpreadConstraints | list | `[]` |  |
| volumeMounts | list | `[]` |  |
| volumes | list | `[]` |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
