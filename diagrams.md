# Diagrams

```mermaid
---
title: GitFlow
---
%%{init: {
    'theme': 'default', 
    'themeVariables': {
      'git0': '#fff4dd',
      'git1': '#92d7b5',
      'git2': '#4babb1',
      'git3': '#169086',
      'gitBranchLabel0': '#000000',
      'gitBranchLabel1': '#000000',
      'gitBranchLabel2': '#000000',
      'gitBranchLabel3': '#000000',
      'gitBranchLabel4': '#000000',
      'commitLabel': '#000000',
      'commitLabelBackground': '#ffffff'
    }
  }
}%%
gitGraph
  commit id: "Add parameters"
  commit id: "Create resource group"
  branch add-network-module
  checkout add-network-module
  commit id: "Add vnet & subnets"
  commit id: "Attach NSGs"
  checkout main
  merge add-network-module
   
  branch update-development-env
  checkout update-development-env
  commit id: "Reference network module"
  checkout main
  merge update-development-env

  branch "..."
  checkout "..."
```

```mermaid
---
title: Update Bicep
---
%%{init: {'theme': 'default'}}%%
graph TD
  A[Create new branch] --> B[Make modifications to Bicep]
  B --> C[Validate locally with PSRule and Bicep lint]
  C --> D[Open pull request]
  D --> E[PR triggers CI workflow]
  E --> F{Workflow fails?}
  F --> |Yes| B
  F --> |No| G[Review PR]
  G --> H[Merge PR to main]
```

```mermaid
---
title: Deploy Bicep
---
%%{init: {'theme': 'default'}}%%
graph TD
  A[Go to *Actions* tab] --> B[Click *Deploy Azure Infrastructure*]
  B --> C[Update parameters]
  C --> D[Run workflow]
```

```mermaid
---
title: Environment Destruction
---
%%{init: {'theme': 'default'}}%%
graph TD
  A[Go to *Actions* tab] --> B[Click *Destroy Azure Infrastructure*]
  B --> C[Update parameters]
  C --> D[Run workflow]
  D --> E[Go to *Issues* tab]
  E --> F[Select the latest *Manual approval...* issue]
  F --> G[Comment the desired response]
```

```mermaid
---
title: Update Resource Abbreviations
---
%%{init: {'theme': 'default'}}%%
graph TD
  A[Go to *Actions* tab] --> B[Click *Update Resource Abbreviations*]
  B --> C[Run workflow]
  C --> F[Review the newly created PR]
  F --> G[Merge PR to main]
  G --> H[Delete PR branch]
```
