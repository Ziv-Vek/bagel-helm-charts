# bagel-helm-charts

Helm charts for Bagel Angle. ArgoCD installs the `bagel` chart once per environment, with that environment's values from [bagel-argo-configs](https://github.com/Ziv-Vek/bagel-argo-configs).

## Charts

| Chart | What it is |
|---|---|
| [`charts/web-app`](charts/web-app/) | A generic chart for one stateless HTTP component. Nothing in it is specific to bagel. |
| [`charts/bagel`](charts/bagel/) | The umbrella: `web-app` twice, as `web` (the nginx site) and `api` (the FastAPI service). No templates of its own, so one install deploys the whole app. |

## How the values are layered

Later layers win:

| Layer | File | Holds |
|---|---|---|
| 1 | `charts/web-app/values.yaml` | Defaults for any component |
| 2 | `charts/bagel/values.yaml` | What differs between web and api in every environment: health paths, nginx's `/tmp`, the secret mount, routing paths, the API's memory |
| 3 | `bagel/values-<env>.yaml` in bagel-argo-configs | The environment: image tag, hosts, settings, secret keys, resources and autoscaling, its ALB |

`global.image.tag` sets the image tag for both components, so one value promotes the whole app. A component's own `image.tag` overrides it.

## What `web-app` renders

| Object | Rendered when |
|---|---|
| Deployment, Service, ServiceAccount, PodDisruptionBudget | always (the PDB can be turned off) |
| ConfigMap | `env` has entries |
| ExternalSecret | `externalSecret.enabled` |
| Ingress | `ingress.enabled` |
| HorizontalPodAutoscaler | `autoscaling.enabled` |

Names are `<release>-<component>`, for example `bagel-web` and `bagel-api`. The chart sets no namespace: ArgoCD's destination chooses it, and the platform config in bagel-argo-configs creates the namespaces with their quotas, network policies and RBAC.

## Key decisions

| Area | Setting | Why |
|---|---|---|
| Pod security | Non-root, read-only root filesystem, all capabilities dropped, no privilege escalation, `RuntimeDefault` seccomp. No service account token mounted. | Passes the Pod Security `restricted` profile; the apps never call the Kubernetes API. |
| Writable folders | An `emptyDir` per path in `writableDirs` | The root filesystem is read-only. nginx needs `/tmp`; the API needs nothing. |
| Resources | Requests 50m CPU and 64Mi; a 128Mi memory limit; no CPU limit | A CPU limit throttles the app even when the node is idle. The API gets 96Mi and 256Mi in the umbrella. Production numbers come from the load test. |
| Rollouts | `RollingUpdate`, `maxSurge: 25%`, `maxUnavailable: 0` | Capacity never drops during a rollout. |
| Shutdown | A 10s `preStop` sleep inside a 30s grace period | The ALB stops routing to a pod before it exits, so rollouts drop no requests. It uses Kubernetes' built-in sleep, so the image needs no shell. |
| Probes | Readiness every 5s; liveness every 10s, restart after 3 failures | Our health endpoints check nothing else, so both use the same path. |
| Autoscaling | Off by default. When on: 2–4 pods at 70% of the CPU request, or at an absolute CPU per pod with `autoscaling.targetCPUAverageValue` (e.g. `540m`); up fast (no window, at most +100% per 15s), down slowly (5-minute window, at most half per minute). `replicas` is left out of the Deployment. | Reacts quickly to load without dropping capacity on a short dip. The HPA owns the replica count. The absolute target is for requests sized for normal traffic: the point to scale out at is then far above the request, and a later change to the request doesn't move it. |
| Disruption budget | `maxUnavailable: 1`, unhealthy pods always evictable | One pod at a time during node maintenance, without ever blocking a drain at 1 replica or on a crash-looping pod. |
| Spreading | Across zones (soft by default, `DoNotSchedule` available) and across nodes (soft), counted per rollout | Survives losing a zone or a node, and a rollout's new pods spread too. |
| Settings | `env` becomes a ConfigMap loaded with `envFrom`, plus a checksum annotation | Pods restart when a setting changes. |
| Secrets | ExternalSecret through a namespaced SecretStore; the Secret is mounted as files, read-only, without `subPath`. Never environment variables. | A rotated secret reaches running pods without a restart. |
| Ingress | AWS Load Balancer Controller, IP targets, one ALB per cluster (IngressGroup). The API's rule (order 10) is checked before the site's catch-all (order 20). | The ALB routes `/api/*` to the API and everything else to nginx. |
| ALB defaults | HTTP 80 redirects to HTTPS 443; TLS 1.3 policy; health checks every 5s with 2 checks to change state and a 2s timeout; 10s deregistration delay | A new pod gets traffic in about 10 seconds instead of over a minute, and old pods are released quickly. |
| ALB annotations | Merged in this order, first wins: `global.ingress.annotations`, the component's `ingress.annotations`, then the health-check path from `probes.path` | Settings for the whole ALB are written once per environment and stay identical for both components. |
| Validation | `values.schema.json` rejects unknown keys, a missing image, ports below 1024, invalid variable names and non-string annotations. Templates stop on min > max replicas, a percentage HPA target without a CPU request, or a `preStop` sleep not shorter than the grace period. | Mistakes stop at render time, before anything reaches a cluster. |

## Releases

A release is a Git tag `bagel-<version>`, matching `version` in `charts/bagel/Chart.yaml` (and `charts/web-app/Chart.yaml`). dev's Application follows `main`, so a chart change reaches dev first; staging and production pin a release tag, and move to a new one by a commit in bagel-argo-configs.

| Tag | Adds |
|---|---|
| `bagel-0.1.0` | The first release |
| `bagel-0.2.0` | `autoscaling.targetCPUAverageValue`: an HPA target in absolute CPU per pod |

## Test locally

Requires [Helm](https://helm.sh/) and [kubeconform](https://github.com/yannh/kubeconform).

```sh
helm dependency build charts/bagel
helm lint charts/web-app -f charts/web-app/ci/full-values.yaml
helm lint charts/bagel -f charts/bagel/ci/test-values.yaml
helm template bagel charts/bagel -f charts/bagel/ci/test-values.yaml \
  | kubeconform -strict -summary -schema-location default \
      -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json'
```

The files in `ci/` are test inputs only; nothing deploys them.

The umbrella has also been installed on [kind](https://kind.sigs.k8s.io/) into a namespace that enforces the `restricted` profile, with the real dev values (minus the ALB). Both pods start, and with External Secrets Operator's fake provider, a changed secret reaches the running API pod without a restart.

## Related repositories

| Repo | Role |
|---|---|
| [bagel](https://github.com/Ziv-Vek/bagel) | The app: site, API, Dockerfiles |
| [bagel-argo-configs](https://github.com/Ziv-Vek/bagel-argo-configs) | What runs where: the values per environment and the ArgoCD Applications |
| [bagel-terraform](https://github.com/Ziv-Vek/bagel-terraform) | The AWS and Cloudflare infrastructure, and the main README for the whole project |
