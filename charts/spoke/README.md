# Spoke charts

Everything under `charts/spoke` is applied on a spoke cluster. The cluster-scoped platform Argo CD installs operators, namespaces, and a second Argo CD. That second instance, `apps-gitops`, is the only controller that syncs the bank application.

## Directory

| Chart | Role |
| --- | --- |
| `py-platform/` | Network policy for the `py-app` namespace |
| `java-platform/` | Network policy for `java-app`, and an optional IngressController |
| `apps-argocd/` | The namespace-scoped Argo CD named `apps-gitops` |
| `apps-bootstrap/` | `Application` objects created inside `apps-gitops` |
| `py-apps/` | Python Deployment, BuildConfig, ImageStream, Service, and Route |
| `java-apps/` | Java equivalent of `py-apps` |

`py-platform` and `java-platform` are spoke platform configuration. `py-apps` and `java-apps` are the workloads. `apps-argocd` and `apps-bootstrap` are the handoff between the privileged Argo CD and the business one.

## Why two charts

The platform instance is cluster-scoped. It creates namespaces, installs operators, and applies the network policy. Its controller can change the cluster. The bank application is not synced by that controller.

`apps-argocd` creates the second instance. It writes three objects into the `apps-gitops` namespace:

- An `ArgoCD` named `apps-gitops`. The OpenShift GitOps operator turns that into a namespace-scoped Argo CD with its own server, repository server, and application controller.
- An `AppProject` (`py-business-apps` or `java-business-apps`). Its destination list is only the workload namespace. `clusterResourceWhitelist` is empty, so it cannot create cluster-scoped objects. Subscriptions, Roles, and RoleBindings are blacklisted.
- A `Role` and `RoleBinding` in the workload namespace for the ServiceAccount `apps-gitops-argocd-application-controller`. That account can manage Deployments, Services, Routes, ImageStreams, and BuildConfigs in that namespace. It has no cluster-admin binding.

`apps-bootstrap` does not install Argo CD and does not deploy the process. It renders `Application` objects whose `metadata.namespace` is `apps-gitops`. Those objects live in the business instance, so `apps-gitops` is the controller that syncs them. The chart skips an entry marked `disabled` or assigned to the `platform-config` project. It refuses an application whose namespace is outside `appsGitops.managedNamespaces`, and it refuses a path that leaves this repository.

The charts are separate because the instance has to exist before an Application can be registered in it.

## Sync waves

`environments/dev/values-py-dev-config.yaml` (and the matching Java and environment files) register three Applications with the platform Argo CD:

| Wave | Application | Chart | Result |
| --- | --- | --- | --- |
| -1 | `py-platform-config` | `charts/spoke/py-platform` | NetworkPolicy in `py-app` |
| 0 | `apps-argocd-instance` | `charts/spoke/apps-argocd` | The `apps-gitops` Argo CD, its project, and its Role |
| 1 | `py-apps-clustergroup` | `charts/spoke/apps-bootstrap` | Application `py-app` inside `apps-gitops` |

Wave 1 also loads `environments/dev/values-py-dev-apps.yaml`. That file sets `py-app.disabled` to `false`. The same entry is `disabled: true` in `values-py-dev-config.yaml`, so the platform chart does not create a second `py-app` Application in the privileged instance.

```mermaid
flowchart TD
  platform["Platform Argo CD on the spoke"]
  platform --> waveM1["wave -1: py-platform"]
  platform --> wave0["wave 0: apps-argocd"]
  platform --> wave1["wave 1: apps-bootstrap"]
  wave0 --> instance["apps-gitops Argo CD"]
  wave1 --> appcr["Application py-app in namespace apps-gitops"]
  instance --> appcr
  appcr --> chart["charts/spoke/py-apps"]
  chart --> workload["Deployment, BuildConfig, ImageStream, Service, Route in py-app"]
```

Java spokes use the same waves with `java-platform`, `java-apps-clustergroup`, and `charts/spoke/java-apps`.

## From the hub to the running process

Advanced Cluster Management on the hub selects a ManagedCluster labeled `clusterGroup=py-dev-config` and applies `values-py-dev-config.yaml` through the spoke's platform Argo CD. That sync follows the waves above. `apps-gitops` then syncs `charts/spoke/py-apps` into the `py-app` namespace.

On dev, that chart's BuildConfig clones `https://github.com/claudiol/bank-demo-apps.git`, uses the `northwater` directory, and builds image tag `dev` into the local ImageStream. The Deployment runs that image. The spoke must be able to reach that Git repository and pull the UBI Python builder image. Test and production turn the build off and expect the tags `qa-1` and `release-1` to already be present.
