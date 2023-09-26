# Requirements

You must have the following installed and available on your machine:

- **Microsoft .NET 7**
- **Microsoft SQL Server Compact running locally or in Docker**
- **Node JS >12.x** (16.11.0)
- **Yarn 1.x**
- https://github.com/coreybutler/nvm-windows

# Configuration
Local overrides of configurations/secret must be done through [Secret Manager](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-6.0&tabs=windows)

These projects have User Secrets:
* EndToEnd.Tests: `ConnectionStrings:DefaultConnection` (see "LocalDB" section below)
* Api.Standalone
* Api.WithReact, Api.WithReact.Tests: `ActiveDirectoryConfig:AppClientSecret` (see "Azure Active Directory" section in the Wiki)

# Database connection
The project comes with connection strings for a docker container specified in `docker-compose.yml`.
Start the DB with `docker-compose up`, then no further setup is required.

## LocalDB
If you are running Windows with a instance of MS LocalDb, you can avoid using Docker for development and for the end-to-end tests by running these commands.

In the "EndToEnd.Tests" project folder:
`dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\mssqllocaldb;Database=MUFFINET-TEST;Trusted_Connection=True;MultipleActiveResultSets=true"`

In the "Api.WithReact" project folder:
`dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\mssqllocaldb;Database=MUFFINET;Trusted_Connection=True;MultipleActiveResultSets=true"`

In the "Api.Standalone" project folder:
`dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=(localdb)\mssqllocaldb;Database=MUFFINET;Trusted_Connection=True;MultipleActiveResultSets=true"`