---
description: >-
  Install a workspace remote runner and register it with a RunWhen workspace.
---

# Kubernetes Self-Hosted Runner (Connected)

Use the dedicated `runner` Helm chart to execute tasks inside your Kubernetes cluster. The combined `runwhen-local` chart is deprecated for runner installations. Standalone [RunWhen Local with Docker](../local-docker.md) and [MCP discovery](../../features/mcp-server.md) remain supported.

## Register a Remote Runner

1. Open your RunWhen workspace and create a remote runner.
2. Give the runner a helpful name (its location).
3. Copy the generated registration token and install instructions. The token carries the workspace, location, and runner-control endpoint. Treat it as a credential.

## Install the Runner Chart

The following example pins the chart to `0.1.3`. Replace `[RUNNER_TOKEN]` with your registration token.

```bash
namespace=runwhen-runner

helm repo add runwhen https://runwhen-contrib.github.io/helm-charts
helm repo update
kubectl create namespace "$namespace"
kubectl create secret generic runwhen-runner-runner-registration-token \
  --from-literal=token="[RUNNER_TOKEN]" -n "$namespace"
helm upgrade --install runwhen-runner runwhen/runner \
  --version 0.1.3 --namespace "$namespace"
```

The chart derives `RUNNER_RESOURCE_PREFIX` from the release name. Release `runwhen-runner` uses prefix `runwhen-runner-`, so its registration Secret is `runwhen-runner-runner-registration-token` with key `token`. Changing the release name requires a matching Secret prefix. Neither `workspaceName` nor `runner.locationName` is a chart value; registration supplies that identity.

The chart deploys a runner and OpenTelemetry collector. The runner creates executor pods as tasks arrive. Image versions and registry access must match your platform; use the versions supplied by your platform operator.

### Proxies and OpenShift

Use a values file for proxy and security settings and add `--values runner-values.yaml` to the install command. See the [pinned runner chart values](https://github.com/runwhen-contrib/helm-charts/blob/runner-0.1.3/charts/runner/values.yaml) for `proxy`, `proxyCA`, `registryOverride`, service-account, and security-context settings. Apply the same values on subsequent upgrades.

For OpenShift, use `oc` to create the project and registration Secret, then install the same chart in that project. Have your cluster administrator review the chart's RBAC and security contexts against the cluster's policies. The dedicated runner chart does not need a workspace-builder discovery role.

## Verify Connectivity

```bash
kubectl get pods -n runwhen-runner
kubectl logs -n runwhen-runner -l app.kubernetes.io/component=runner --tail=50
```

Confirm the runner appears connected in the workspace. Executor pods appear when work arrives; no workspace-builder pod is expected.

## Configure Discovery Separately

Installing the runner chart does not configure discovery or upload workspace content. Set up discovery connections and credentials in your platform workspace, or use standalone RunWhen Local and [upload generated content](../../features/upload-to-runwhen-platform.md).

For the full platform walkthrough, see the [remote-runner installation guide](https://docs.runwhen.com/docs/install/saas-private-runner/).
