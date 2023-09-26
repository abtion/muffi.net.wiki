# CI
This action runs tests on both the frontend and the backend. If successful the application is deployed to Azure.

# Dependabot
Dependabot is setup to update GitHub Actions daily. NuGet and NPM Packages are updated weekly.

## auto-merge
Dependabot is set to auto-merge minor changes.

# Azure Staging Environment
MuffiNet is deployed to Azure in the CI action.

## App Service `muffi.net`
The staging environment is located [here](https://muffi-net.azurewebsites.net/).

## SQL Database `muffi-net-sql-db`
The database does not currently contain any data. Connect information in 1Password.
