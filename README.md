# argocd-deploy-dispatch (Composite Action)

This repository provides a reusable GitHub composite action that dispatches a `repository_dispatch` event to a target repository. It is designed for triggering ArgoCD automation that updates image tags for one or more applications on a specific cluster and project.

## What it does

The action sends a `tag-update` repository dispatch event with the following JSON payload:

```json
{
  "tag": "<image-tag>",
  "cluster_name": "<cluster>",
  "project": "<project>",
  "applications": "app1,app2,app3"
}
```

Your target repository should have a workflow listening for `repository_dispatch` with `types: [tag-update]` and handle the payload accordingly (e.g., open PRs to bump tags, commit updates, etc.).

## Inputs

- `environment` (optional): The environment to deploy to. Used only for environment scoping in the calling workflow if desired.
- `applications` (required): Comma-separated list of applications to deploy.
- `cluster_name` (required): The cluster name.
- `tag` (required): The image tag to deploy.
- `project` (required): The project to deploy to.
- `repository` (required): The target `owner/repo` that receives the dispatch.
- `token` (required): A Personal Access Token with `repo` scope, used to call the `repository-dispatch` API.

## Required secrets/vars in the caller

- Secret `ACTIONS_PAT`: Personal Access Token.
- Var `ARGOCD_REPO`: Target repo in `owner/repo` format, e.g. `your-org/argocd-configs`.

## Example usage (caller workflow)

Create a workflow in the caller repository, for example: `.github/workflows/deploy.yaml`:

```yaml
name: Deploy a Service or List of Services to a Cluster

on:
  workflow_dispatch:
    inputs:
      environment:
        type: string
        description: "The environment to deploy to"
      applications:
        type: string
        description: "The list of applications to deploy, comma separated"
        required: true
      cluster_name:
        type: string
        description: "The cluster to deploy to"
        required: true
      tag:
        type: string
        description: "The image tag to deploy"
        required: true
      project:
        type: string
        description: "The project to deploy to"
        required: true

jobs:
  deploy_service:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - name: Dispatch deploy to ARGOCD repo
        uses: osnatashush/argocd-deploy-action@v1
        with:
          token: ${{ secrets.ACTIONS_PAT }}
          repository: ${{ vars.ARGOCD_REPO }}
          tag: ${{ inputs.tag }}
          cluster_name: ${{ inputs.cluster_name }}
          project: ${{ inputs.project }}
          applications: ${{ inputs.applications }}
```

This mirrors your original job but uses this composite action internally to perform the `repository-dispatch`.

## Notes

- Ensure the PAT in `ACTIONS_PAT` has access to the target repo specified by `ARGOCD_REPO`.
- The target repository must implement a `repository_dispatch` triggered workflow for `tag-update` events.
