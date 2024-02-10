## Branch Protection Rules

To effectively use this repository, it is recommended to enforce branch protection rules. This will ensure that the main branch is protected from direct commits and that pull requests are required to merge changes.

![protection-rules](assets/images/github/protection-rules.webp)

## Environments

The GitHub environments should mirror the environments in the `bicep` directory. This will allow for a consistent experience across the repository.

![environments](assets/images/github/environments.webp)

Each environment should have a set of secrets regarding the Azure Service Principal used to authenticate with Azure.

Specifically, the following secrets should be created:

![production-environment](assets/images/github/production-environment.webp)

`AZURE_CLIENT_SECRET` is not needed because this repository uses OIDC authentication (see [Azure](Azure.md) for more information).

## Permissions

For the `update_resource_abbreviations.yaml` workflow to able to create a pull request enable the following:

![allow-pr](assets/images/github/allow-pr.webp)
