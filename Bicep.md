## Modules

Modules help organize and reuse Bicep files by encapsulating related Azure resources. A well-structured module improves reusability and maintainability.

A module is not meant to encapsulate every resource in a Bicep file. Instead, a module should encapsulate a set of resources that are related to each other and can be reused across multiple deployments. For example, a module could encapsulate a set of resources that are used to deploy an application, a database, or a network.

The following is an example of how to organize modules:

```text
modules/
├─ network/
│  ├─ main.bicep
│  ├─ README.md
├─ database/
│  ├─ main.bicep
│  ├─ README.md
├─ ingress/
│  ├─ main.bicep
│  ├─ README.md
├─ application/
│  ├─ main.bicep
│  ├─ README.md
```

## Stacks

Stacks are reusable infrastructure templates designed for deployment across multiple environments (dev, staging, prod). They consolidate common resources, allowing for centralized management and consistency.

The recommended way to organize stacks is to create a directory for each stack and place the Bicep files in that directory. The directory should also contain a `README.md` file that describes the stack and how to use it, as well as a parameters file that contains the parameters for the stack.

The following is an example of how to organize stacks:

```text
stacks/
├─ etl/
│  ├─ main.bicep
│  ├─ main.bicepparam
│  ├─ README.md
├─ openai-bot/
│  ├─ main.bicep
│  ├─ main.bicepparam
│  ├─ README.md
```

## Environments

Environments represent the context in which resources are deployed (development, staging, production). Each environment has its own configuration and parameterization.

The recommended way to organize environments is to create a directory for each environment and place the Bicep files in that directory. The directory should also contain a `README.md` file that describes the environment and how to use it, as well as a parameters file that contains the parameters for the environment.

The following is an example of how to organize environments:

```text
environments/
├─ development/
│  ├─ main.bicep
│  ├─ main.bicepparam
│  ├─ README.md
├─ staging/
│  ├─ main.bicep
│  ├─ main.bicepparam
│  ├─ README.md
├─ production/
│  ├─ main.bicep
│  ├─ main.bicepparam
│  ├─ README.md
```

## Documentation

All the Bicep files should be well-documented.

[bicep-docs](https://github.com/christosgalano/bicep-docs) is a command-line tool that fits perfectly with the recommended structure above. It can be used to generate documentation for Bicep files.

## Resource Abbreviations

Naming conventions play an important role in maintaining a clean and consistent Azure environment.

At the root of the `bicep` directory is a file called `abbreviations.json`. This file contains a list of Azure resource abbreviations and can be included in Bicep modules to ensure that the resources are named consistently.

![abbreviations-1](assets/images/bicep/abbreviations-1.webp)

![abbreviations-2](assets/images/bicep/abbreviations-2.webp)

The `update_abbreviations.yaml` workflow is used to update the `abbreviations.json` file. It runs on a schedule, but also offers a manual trigger.

Essentially it runs the `update_abbreviations.py` script, which fetches the latest list of Azure resource abbreviations from the [Microsoft Learn](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations) and updates the `abbreviations.json` file.

Then it commits the changes to a new branch and creates a pull request.

![update-abbreviations-pr](assets/images/bicep/update-abbreviations-pr.webp)

## Linting

Linting is the process of checking the Bicep files for errors and enforcing coding standards.

To customize the linting rules modify `bicepconfig.json`.

More information can be found [here](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-config).

## PSRule

PSRule is a tool that can be used to validate Bicep files.

`ps-rule.yaml` is the PSRule configuration file and must reside in the root of the directory.

The `.ps-rule` directory contains custom PSRule configuration and rules.

In this template repository, it contains a file named `Org.Rule.yaml` which is a custom PSRule rule, and ensures that all resources have valid tags for environment and criticality.

```yaml
apiVersion: github.com/microsoft/PSRule/v1
kind: Rule
metadata:
  name: Org.Azure.Tags
spec:
  with:
    - PSRule.Rules.Azure\Azure.Resource.SupportsTags
  condition:
    allOf:
      - in:
          - 'dev'
          - 'development'
          - 'prod'
          - 'production'
        field: 'tags.environment'
      - in:
          - 'low'
          - 'medium'
          - 'high'
          - 'business unit-critical'
          - 'mission-critical'
        field: 'tags.criticality'
```

![psrule-custom-rule](assets/images/bicep/psrule-custom-rule.webp)

To learn how to write custom PSRule rules and configurations, refer to the [PSRule documentation](https://azure.github.io/PSRule.Rules.Azure/).
