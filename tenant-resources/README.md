# Tenant resources for PipelineRuns

These manifests define resources Capsule copies from
`tekton-tenant-resources` into each tenant namespace where the corresponding
PipelineRuns will run. Configure Capsule to replicate the ServiceAccount,
RoleBindings, and cache-cleanup CronJob to eligible tenant namespaces. The
referenced ClusterRoles are cluster-scoped and remain defined under
`triggers/rbac`.

The Maven and Node cache PVCs are declared as `rawItems` by the
`GlobalTenantResource` in the Flux repository. Capsule creates a fresh claim in
each tenant namespace so each claim receives its own PersistentVolume; do not
replicate a bound source PVC across tenants.

## Cache lifecycle

These PVCs are mounted by name in PipelineRuns, so they remain after a task or
PipelineRun finishes. Later runs in the same tenant namespace can reuse the
same cache. The Maven local repository keeps downloaded artifacts. The Node
pipeline keeps each package's `node_modules` directory and clears other files
from that package's cache directory after a build. The weekly cleanup CronJob
deletes files that have not been modified in over 30 days, so older cache
entries may need to be downloaded again. Each tenant has its own claims and
does not share these caches with other tenants.

TriggerTemplates bind these Secrets in the PipelineRun namespace. This
repository does not create them, so the active pipeline inputs must exist in
the target namespace under the names their TriggerTemplates reference:

- `docker-config` for container and chart registry authentication
- `ssh-credentials` for Git access
- `maven-settings` for Maven builds

The credential provisioning configuration must produce these names, or the
TriggerTemplates must be updated to match the names it produces.

The `tekton-pipeline-runner-deployment-reader` ClusterRole is used through a
RoleBinding by the `helm-chart-oci-publish` Pipeline to check a deployment in
the namespace named by `ENVIRONMENT`. If that differs from the PipelineRun
namespace, create the RoleBinding in the environment namespace and make the
tenant's `tekton-pipeline-runner` ServiceAccount its subject. This is separate
from the tenant-local RoleBinding above.
