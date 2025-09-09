# SampleAzureApp

This is a sample ASP.NET Core web application for testing Azure App Service deployment.

## Features
- Homepage
- Health check endpoint (`/health`)

## How to Run
1. Ensure you have the .NET SDK installed.
2. Run the app:
   ```powershell
   dotnet run
   ```
3. Visit `http://localhost:5000` in your browser.

## Deployment
This app is ready for deployment to Azure App Service.

## Health Check
- Endpoint: `/health`
- Returns: `Healthy` if the app is running.
