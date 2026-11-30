# Tenant resources for PipelineRuns

These manifests define namespaced resources that must be copied from
`tekton-tenant-resources` into each tenant namespace where the corresponding
PipelineRuns will run. Configure Capsule to replicate the ServiceAccount,
RoleBindings, PVCs, and the cache-cleanup CronJob to eligible tenant
namespaces. The referenced ClusterRoles are cluster-scoped and remain defined
under `triggers/rbac`.

PipelineRun templates also mount these Secrets in the PipelineRun namespace;
they must be provisioned there by the components that manage the credentials:

- `docker-config` for container and chart registry authentication
- `ssh-credentials` for Git access
- `maven-settings` for Maven builds
- `node-settings` for Node builds

The `tekton-pipeline-runner-deployment-reader` ClusterRole is used through a
RoleBinding in the namespace named by `ENVIRONMENT`. That binding must be
created in each environment namespace that a pipeline checks; it is separate
from the tenant-local binding above when `ENVIRONMENT` differs from the
PipelineRun namespace.
