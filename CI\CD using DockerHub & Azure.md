# CI/CD using Docker Hub and Azure Container Apps

Docker Hub stores the application image. GitHub Actions builds and pushes it; Azure Container Apps pulls the commit-specific image directly from Docker Hub. No Azure Container Registry (ACR) is required.

Save this workflow as `.github/workflows/docker-publish.yml`.

```yaml
name: Build and Deploy to Azure

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

concurrency:
  group: deploy-main
  cancel-in-progress: true

env:
  DOCKERHUB_USERNAME: ${{ vars.DOCKERHUB_USERNAME }}
  IMAGE_NAME: support-tracker
  RESOURCE_GROUP: rg-support-tracker-assessment
  CONTAINER_APP: support-tracker

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 30

    steps:
      # 1. Checkout source code
      - name: Checkout
        uses: actions/checkout@v4

      # 2. Configure .NET
      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.0.x'

      # 3. Run backend tests
      - name: Run Tests
        run: |
          dotnet test backend/SupportTracker.Tests/SupportTracker.Tests.csproj \
            --configuration Release

      # 4. Authenticate with Docker Hub
      - name: Docker Hub Login
        uses: docker/login-action@v4
        with:
          username: ${{ vars.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      # 5. Build Docker image
      - name: Build Image
        run: |
          docker build --platform linux/amd64 \
            -t "$DOCKERHUB_USERNAME/$IMAGE_NAME:$GITHUB_SHA" \
            -t "$DOCKERHUB_USERNAME/$IMAGE_NAME:assessment" .

      # 6. Push Docker images
      - name: Push Image
        run: |
          docker push "$DOCKERHUB_USERNAME/$IMAGE_NAME:$GITHUB_SHA"
          docker push "$DOCKERHUB_USERNAME/$IMAGE_NAME:assessment"

      # 7. Authenticate Azure using OIDC
      - name: Azure Login
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      # 8. Deploy to Azure Container Apps
      - name: Deploy
        run: |
          az containerapp update \
            --name "$CONTAINER_APP" \
            --resource-group "$RESOURCE_GROUP" \
            --image "docker.io/$DOCKERHUB_USERNAME/$IMAGE_NAME:$GITHUB_SHA" \
            --only-show-errors --output none

      # 9. Verify deployment
      - name: Verify Deployment
        run: |
          IMAGE="docker.io/$DOCKERHUB_USERNAME/$IMAGE_NAME:$GITHUB_SHA"
          REVISION=$(az containerapp show \
            --name "$CONTAINER_APP" \
            --resource-group "$RESOURCE_GROUP" \
            --query properties.latestRevisionName -o tsv)

          DEPLOYED_IMAGE=$(az containerapp revision show \
            --name "$CONTAINER_APP" \
            --resource-group "$RESOURCE_GROUP" \
            --revision "$REVISION" \
            --query 'properties.template.containers[0].image' -o tsv)

          test "$DEPLOYED_IMAGE" = "$IMAGE"

          for i in {1..24}; do
            STATUS=$(az containerapp revision show \
              --name "$CONTAINER_APP" \
              --resource-group "$RESOURCE_GROUP" \
              --revision "$REVISION" \
              --query properties.healthState -o tsv)

            if [ "$STATUS" = "Healthy" ]; then
              echo "Deployment successful: $REVISION"
              exit 0
            fi

            sleep 10
          done

          echo "Deployment verification failed"
          exit 1
```

## Required GitHub settings

| Type | Name | Purpose |
|---|---|---|
| Variable | DOCKERHUB_USERNAME | Docker Hub username |
| Secret | DOCKERHUB_TOKEN | Docker Hub personal access token with read/write access |
| Variable | AZURE_CLIENT_ID | Federated deployment identity |
| Variable | AZURE_TENANT_ID | Azure tenant |
| Variable | AZURE_SUBSCRIPTION_ID | Azure subscription |

## One-time Azure configuration (private Docker Hub repository)

Configure the existing Container App's registry credentials with a separate read-only Docker Hub token. If already configured, there is no need to repeat this step.

From an authenticated Azure CLI session on a trusted workstation, run:

```bash
read -r -s -p "Docker Hub read-only token: " DOCKERHUB_READ_TOKEN
echo
az containerapp registry set \
  --name support-tracker \
  --resource-group rg-support-tracker-assessment \
  --server docker.io \
  --username arunagu003 \
  --password "$DOCKERHUB_READ_TOKEN" \
  --only-show-errors --output none
unset DOCKERHUB_READ_TOKEN
```

For a public image, Docker Hub registry credentials are not required to pull the image (subject to rate limits). For a private image, Azure must have valid pull credentials independently of the GitHub Actions push token.

## Deployment flow

Push to main → GitHub Actions → .NET tests → Docker build → Docker Hub push → Azure OIDC login → Azure Container Apps pulls Docker Hub image → revision and image verification.

The workflow assumes an existing Container App, a Docker Hub repository, and an Azure federated identity authorized to update the app. The health check verifies the configured image and revision health; it is not a full authenticated end-to-end test. In production, pin actions to full commit SHAs and isolate deployment permissions in a protected deployment job.

References:
- https://docs.docker.com/build/ci/github-actions/test-before-push/
- https://learn.microsoft.com/cli/azure/containerapp/registry
