# Exchange Rates Web – Architecture Overview

## 1. System context
The application consists of a React frontend and an ASP.NET Core Web API backend. The frontend requests currency data from the backend over HTTP. The backend delegates application operations to the business logic layer, which uses data-access repositories to obtain currency and exchange-rate information.

    React Frontend -- HTTP (Axios) --> ASP.NET Core Web API
                                              |
                                       Business Logic (BL)
                                              |
                                        Data Access (DAL)
                                              |
                                  External Exchange Rate API

## 2. Frontend
The frontend is built with React 18 and Vite.
- App.jsx coordinates currency selection, API requests, state, and the results view.
- CurrencySelect.jsx loads available currencies and provides a searchable selection control using React Select.
- RatesTable.jsx renders exchange-rate results using TanStack React Table.
- Axios is used for HTTP communication with the backend.

When a user selects a base currency, the frontend requests its exchange rates and transforms the returned conversion-rate map into rows for the table.

## 3. ASP.NET Core Web API
The Web API project hosts HTTP endpoints and configures dependency injection, CORS, Swagger in development, static-file handling, and controller routing.

ExchangeRatesController exposes an endpoint for retrieving exchange rates by base currency. The currency controller provides the list used by the frontend selector.

## 4. Business Logic layer
The BL project defines service contracts and implementations, including IExchangeRateService / ExchangeRateService and ICurrencyService / CurrencyService.

The services coordinate application-level retrieval and validate returned data. The exchange-rate service handles missing or incomplete rate data and translates failures into HTTP-related exceptions for the API layer.

## 5. Data Access layer
The DAL project contains repository interfaces, repository implementations for currencies and exchange rates, and models representing currencies, exchange rates, and the external API response.

ExchangeRatesRepo makes the external API request and deserializes the JSON response with Newtonsoft.Json. CurrenciesRepo supplies the currency options used by the application.

## 6. Main request flow
1. The frontend loads and requests the available currency options from the Web API.
2. The user selects a base currency.
3. The frontend sends a request to the exchange-rates endpoint using Axios.
4. The API controller calls the business logic service.
5. The service retrieves the data through the DAL repository.
6. The repository calls the external exchange-rate API and deserializes its response.
7. The result travels back through the service and controller to the frontend.
8. The frontend maps the conversion rates into table rows and displays them.

## 7. Configuration and local setup
The frontend and backend currently use local development URLs. Ensure configured URLs and ports match the local launch settings. External API credentials should be stored in secure configuration or environment variables rather than committed to source code.
