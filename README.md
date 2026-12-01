# Tekton resources

This repository contains the Tekton Pipelines and Triggers resources used to
run build and deployment pipelines in tenant namespaces.

## Repository layout

- `catalog/` contains the Pipelines and Tasks shared through Tekton's Cluster
  Resolver in the `tekton-catalog` namespace.
- `triggers/` contains the central EventListeners, TriggerBindings,
  TriggerTemplates, and their RBAC in the `tekton-triggers` namespace. The
  TriggerTemplates create PipelineRuns in the namespace supplied by each
  triggering event.
- `tenant-resources/` contains the source resources that Capsule should copy
  from `tekton-tenant-resources` into eligible tenant namespaces. See its
  [README](tenant-resources/README.md) for the required resources and Secrets.
- `install/` contains the Tekton Pipelines, Triggers, Dashboard, and Interceptor
  installation manifests.

## Bootstrap image

The deployment sequence in `nguiland-ops-deploy/scripts/deploy.sh` creates the
one-time PipelineRun for the `git-event-listener` image after Forgejo, its PAT
provisioner, the Tekton catalog, and the runner resources are ready. The run
reads the `cicd/git-event-listener` Flux GitRepository and pushes the image to
the `nguiland` Forgejo organization, authenticating with
`cicd/forgejo-docker-config`.

The PAT provisioner creates `forgejo-docker-config` alongside its basic-auth
PAT Secret. The target namespace must also have the `tekton-pipeline-runner`
ServiceAccount and `ssh-credentials` Secret. The PipelineRun remains after it
finishes. To retry a failed bootstrap, delete it and run `deploy.sh` again.

The `cicd` Capsule Tenant must have the `platform.nguiland.org/tekton: "true"`
label so Capsule copies the Tekton runner ServiceAccount and RoleBindings into
the namespace. The existing PipelineRun cleanup job deletes completed runs
after they are at least 60 minutes old. If cleanup removes the run, the next
deployment recreates it.
