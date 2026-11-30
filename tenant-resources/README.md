# Tenant resources for PipelineRuns

These manifests define namespaced resources that must be copied from
`tekton-tenant-resources` into each tenant namespace where the corresponding
PipelineRuns will run. Configure Capsule to replicate the ServiceAccount,
RoleBindings, PVCs, and the cache-cleanup CronJob to eligible tenant
namespaces. The referenced ClusterRoles are cluster-scoped and remain defined
under `triggers/rbac`.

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
