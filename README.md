# ITI Final Project Angular

An Angular web client for a delivery and order-management system. The application provides role-specific screens for administrators, employees, merchants, and delivery representatives, and communicates with a separate Web API.

## Technology

- Angular 17 (the project was generated with Angular CLI 17.3.5; package manifests specify Angular 17.3 dependency ranges)
- TypeScript `~5.4.2` and RxJS `~7.8.0`
- Angular Router, reactive forms, and `HttpClient`
- Bootstrap 5, Bootstrap Icons, and SweetAlert2
- Angular server rendering and prerender support are configured in the build
- Karma and Jasmine for unit tests

Use a Node.js and npm version compatible with Angular CLI 17. The repository does not pin a Node.js or npm version.

## Getting started

Install dependencies from the lockfile and start the development server:

```bash
npm ci
npm start
```

The `start` script runs `ng serve -o`, opening the application at `http://localhost:4200/`. The Angular development server watches source files and rebuilds as they change.

## Application features

- **Shared:** login, home, order listing and editing, and order reporting with search, status/date filtering, pagination, and order summaries.
- **Administrators:** manage merchants, representatives, branches, governorates, cities, employees, and role permissions.
- **Employees:** view orders and manage settings.
- **Merchants:** create orders, including customer details, destination, shipping, payment, and product information.
- **Representatives:** view assigned orders and update their delivery status.

Routes for the administrator, employee, merchant, and representative areas are lazy-loaded and protected by role-specific route guards. The login flow obtains a JWT from the API; an HTTP interceptor adds it as a bearer token to requests when present. The token is stored in a cookie, while role and user identifiers are stored in browser local storage.

## Project layout

```text
src/
  app/             Shared application shell, routes, authentication, guards, and services
  admin/           Administrator pages, routing, services, and API DTOs
  employee/        Employee pages, routing, and settings
  merchant/        Order creation, routing, and services
  representative/  Assigned-order views and delivery updates
  assets/          Images, styles, icons, and bundled third-party assets
  main.ts          Browser application bootstrap
  main.server.ts   Server-rendered application bootstrap
```

Shared feature components and services are under `src/app/shared-module/`. API request and response types, enums, and generic CRUD service code are kept alongside the feature areas that use them.

## Web API configuration

The UI expects a separately running backend. Most request URLs in the source currently point to `http://localhost:5241/api/`, including login (`/login`), logout (`/logout`), orders (`/Orders`, `/OrderPage`), order options, and representative order operations. Administrative screens also call resource endpoints for cities, governorates, branches, merchants, employees, representatives, and role permissions.

**API URLs are hard-coded in components and services.** There is no `src/environments/` configuration in this repository, so changing the backend host or port requires updating those source references. The current source also contains exceptions: the employee order list requests `https://localhost:7057/api/orders`, and the representative service uses an HTTPS URL on port `5241`. These values do not match the predominant HTTP URL. Check the backend's listening URLs and TLS setup before running those flows.

When the UI and API use different origins, the API must allow the UI origin through its CORS configuration. A browser may also block mixed-content requests if a deployed HTTPS UI calls an HTTP API. Configure the API URLs and transport consistently before deployment; `localhost` references are for local development and are not production configuration.

## Build, test, and serve

```bash
npm run build
npm test
npm run watch
```

- `npm run build` runs the Angular production build. Output is written to `dist/iti.final-project.angular/`; the build configuration includes server rendering and prerendering.
- `npm test` runs the configured Karma/Jasmine unit tests. A Chrome-compatible browser is needed by the configured Karma Chrome launcher.
- `npm run watch` runs a development build in watch mode.

After building, the package also defines an SSR server command:

```bash
npm run serve:ssr:ITI.FinalProject.Angular
```

There is no end-to-end test script or e2e runner configured in `package.json`.
