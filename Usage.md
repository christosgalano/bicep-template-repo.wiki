## Usage

This repository is designed to streamline your Bicep-related Azure projects. Here's a guide on how to use this template repository:

### Develop

The development process is managed by the `ci.yaml` GitHub Actions workflow. This workflow is triggered on pull requests and workflow calls. It performs the following tasks:

1. Create a new branch for your changes. The branch name should be descriptive of the changes you're making.
2. Make your changes in this branch and commit them. Each commit should be a small, self-contained change with a descriptive message.
3. Once you've made all your changes, switch back to the main branch and merge your feature branch into it. This will apply your changes to the main branch.


### Example

![example](assets/images/usage/example.webp)

## Deploy

The deployment process is managed by the `deploy.yaml` GitHub Actions workflow. This workflow is triggered manually (workflow_dispatch). It performs the following tasks:

1. Go to the Actions tab in GitHub.
2. Click on the "Deploy Azure Infrastructure" workflow.
3. Update the parameters as needed for your deployment.
4. Run the workflow. This will deploy your Bicep files to Azure.

![deploy](assets/images/usage/deploy.webp)

## Destroy

The destruction process is managed by the `destroy.yaml` GitHub Actions workflow. This workflow is also triggered manually (workflow_dispatch). It performs the following tasks:

1. Go to the Actions tab in GitHub.
2. Click on the "Destroy Azure Infrastructure" workflow.
3. Update the parameters as needed for your destruction.
4. Run the workflow. This will start the process of destroying the environment.
5. Go to the Issues tab in GitHub.
6. Select the latest "Manual approval..." issue. This is a safety measure to ensure that environments aren't destroyed accidentally.
7. Comment on the desired response to approve or deny the destruction.

![destroy](assets/images/usage/destroy.webp)
