
name: Build and Deploy to Azure

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

env:
  ACR_NAME: supporttrackeracr
  IMAGE_NAME: support-tracker
  RESOURCE_GROUP: rg-support-tracker-assessment
  CONTAINER_APP: support-tracker

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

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

      # 4. Authenticate Azure using OIDC
      - name: Azure Login
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      # 5. Authenticate with ACR
      - name: ACR Login
        run: az acr login --name $ACR_NAME

      # 6. Build Docker image
      - name: Build Image
        run: |
          docker build --platform linux/amd64 \
            -t $ACR_NAME.azurecr.io/$IMAGE_NAME:$GITHUB_SHA \
            -t $ACR_NAME.azurecr.io/$IMAGE_NAME:assessment .

      # 7. Push Docker images
      - name: Push Image
        run: |
          docker push $ACR_NAME.azurecr.io/$IMAGE_NAME:$GITHUB_SHA
          docker push $ACR_NAME.azurecr.io/$IMAGE_NAME:assessment

      # 8. Deploy to Azure Container Apps
      - name: Deploy
        run: |
          az containerapp update \
            --name $CONTAINER_APP \
            --resource-group $RESOURCE_GROUP \
            --image $ACR_NAME.azurecr.io/$IMAGE_NAME:$GITHUB_SHA

      # 9. Verify deployment
      - name: Verify Deployment
        run: |
          REVISION=$(az containerapp show \
            --name $CONTAINER_APP \
            --resource-group $RESOURCE_GROUP \
            --query properties.latestRevisionName -o tsv)

          for i in {1..24}; do
            STATUS=$(az containerapp revision show \
              --name $CONTAINER_APP \
              --resource-group $RESOURCE_GROUP \
              --revision "$REVISION" \
              --query properties.healthState -o tsv)

            if [ "$STATUS" = "Healthy" ]; then
              echo "Deployment successful"
              exit 0
            fi

            sleep 10
          done

          echo "Deployment verification failed"
          exit 1