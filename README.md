# misc-deployments

Kubernetes deployment manifests for GEWIS apps whose application code lives
outside a dedicated `*-deployments` repository. Flux reconciles these from
[GEWIS/k8s-apps](https://github.com/GEWIS/k8s-apps), which holds the
`GitRepository` source and `Kustomization` wiring for each app; the namespace,
RBAC, quota and limit range come from the `app-namespace` component there.

| App | Flux path | Cluster |
| --- | --- | --- |
| [clio](clio/) | `./clio` | clio-prod |
| [music](music/) | `./music` | music-prod |
| [symposium](symposium/) | `./symposium/overlays/production` | symposium-prod |

Each app dir is self-contained: `kustomize build <app-dir-or-overlay>` renders
what Flux applies. Sealed secrets were generated with `kubeseal` against the
production cluster; templates and sealing scripts sit next to them.
