# Connect Flows

This repository contains Amazon Connect contact flow definitions. Changes pushed to the `main` branch are automatically deployed to the dev environment, then promoted to production after approval.

## How to Update a Flow

1. Edit the JSON file in `flows/` (e.g., `flows/inbound-greeting.json`)
2. Commit and push to `main`
3. Pipeline automatically deploys to **dev**
4. Test by dialing the dev number
5. Approve in CodePipeline to deploy to **prod**

## Flow Format

Flows use Amazon Connect's flow-language JSON format:

```json
{
  "Version": "2019-10-30",
  "StartAction": "action-id",
  "Actions": [...]
}
```

## Pipeline

The flow deployment pipeline is managed by the `terraform-connect` infrastructure repo.
