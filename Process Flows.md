# Process Flows

```mermaid
---
title: GitHub Flow
---
gitGraph
  commit id: "Initial commit"
  branch "add-resource-group-dev"
  checkout "add-resource-group-dev"
  commit id: "Update parameters"
  commit id: "Add resource group"
  checkout main
  merge "add-resource-group-dev"

  branch add-network-module
  checkout add-network-module
  commit id: "Add vnet & subnets"
  commit id: "Attach NSGs"
  checkout main
  merge add-network-module

  branch add-network-dev
  checkout add-network-dev
  commit id: "Reference network module in dev"
  commit id: "Update PSRule excluded rules"
  commit id: ".."
  checkout main
  merge add-network-dev

  branch add-network-prod
  checkout add-network-prod
  commit id: "Reference network module in prod"
  commit id: "Update outputs"
  commit id: "..."
  checkout main
  merge add-network-prod

  branch "..."
  checkout "..."
```

---

```mermaid
---
title: Update Bicep
---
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

---

```mermaid
---
title: Deploy Bicep
---
graph TD
  A[Go to *Actions* tab] --> B[Click *Deploy Azure Infrastructure*]
  B --> C[Update parameters]
  C --> D[Run workflow]
```

---

```mermaid
---
title: Environment Destruction
---
graph TD
  A[Go to *Actions* tab] --> B[Click *Destroy Azure Infrastructure*]
  B --> C[Update parameters]
  C --> D[Run workflow]
  D --> E[Go to *Issues* tab]
  E --> F[Select the latest *Manual approval...* issue]
  F --> G[Comment the desired response]
```

---

```mermaid
---
title: Update Resource Abbreviations
---
graph TD
  A[Go to *Actions* tab] --> B[Click *Update Resource Abbreviations*]
  B --> C[Run workflow]
  C --> F[Review the newly created PR]
  F --> G[Merge PR to main]
  G --> H[Delete PR branch]
```
