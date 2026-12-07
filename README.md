# Exchange Rates Web

A full-stack web application for browsing currency exchange rates. Users select a base currency and view its conversion rates against other currencies in a tabular interface.

## Features
- Currency selection through a searchable dropdown.
- Retrieval of the available currency list from the backend.
- Fetching exchange-rate data for the selected base currency from an external exchange-rate API.
- Display of base currency, target currency, and conversion rate in a structured table.
- Backend handling of missing data and server errors.

## Technology stack
**Frontend:** React 18, Vite, Axios, React Select, TanStack React Table.

**Backend:** C# / .NET 8, ASP.NET Core Web API, dependency injection, Newtonsoft.Json.

## Architecture
The backend solution separates responsibilities into three projects/layers:
- backend — ASP.NET Core Web API controllers and application configuration.
- BL — business logic and service interfaces/implementations.
- DAL — data access, external API communication, and data models.

The frontend is a separate React application consuming the Web API.

See [Architecture Overview](docs/ARCHITECTURE.md) for layer responsibilities and the request flow.

## Running locally

### Backend
1. Open backend/backend/backend.sln in Visual Studio.
2. Restore NuGet packages.
3. Run the ASP.NET Core project.

### Frontend
1. Open a terminal in the frontend directory.
2. Run npm install.
3. Run npm run dev.

The frontend source currently uses local API base URLs. Update the local frontend/backend URLs and ports to match your development environment. Configure external API credentials securely and do not commit keys to source control.

## Repository layout
- frontend/ — React + Vite client
- backend/backend/ — ASP.NET Core Web API
- backend/BL/ — business logic layer
- backend/DAL/ — data access layer and models
- docs/ — architecture and technical documentation
