# misc-deployments

Kubernetes deployment manifests for GEWIS apps whose application code lives
outside a dedicated `*-deployments` repository. Flux reconciles these from
[GEWIS/k8s-apps](https://github.com/GEWIS/k8s-apps), which holds the
`GitRepository` source and `Kustomization` wiring for each app; the namespace,
RBAC, quota and limit range come from the `app-namespace` component there.

| App | Flux path | Namespace |
| --- | --- | --- |
| [gelift-tracker](gelift-tracker/) | `./gelift-tracker/overlays/k3s` | gelift-tracker-prod |
| [symposium](symposium/) | `./symposium/overlays/production` | symposium-prod |

Each app dir is self-contained: `kubectl kustomize <app-dir-or-overlay>`
renders what Flux applies. Sealed secrets were generated with `kubeseal`
against the target cluster; templates and sealing scripts sit next to them.
See each app's README for its secrets workflow.
