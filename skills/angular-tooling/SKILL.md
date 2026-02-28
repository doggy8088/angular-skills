---
name: angular-tooling
description: Use Angular CLI v10 tooling for project setup, code generation, build/test/lint workflows, and angular.json configuration.
---

# Angular Tooling (Angular 10)

Use Angular CLI v10 with NgModule-first workflows.

## Create Project

```bash
npx @angular/cli@10 new my-app --routing --style=scss
```

## Common Generation Commands

```bash
ng g module features/orders --routing
ng g component features/orders/order-list --module features/orders/orders.module
ng g service core/services/auth
ng g guard core/guards/auth
ng g interceptor core/interceptors/auth
ng g directive shared/directives/highlight
ng g pipe shared/pipes/format-currency
```

## Development and Build

```bash
ng serve
ng build
ng build --prod
```

## Test and Lint

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
ng lint
```

## angular.json (Angular 10 Builders)

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:browser"
        },
        "serve": {
          "builder": "@angular-devkit/build-angular:dev-server"
        },
        "test": {
          "builder": "@angular-devkit/build-angular:karma"
        },
        "lint": {
          "builder": "@angular-devkit/build-angular:tslint"
        },
        "server": {
          "builder": "@angular-devkit/build-angular:server"
        }
      }
    }
  }
}
```

## Environment Files

```typescript
// environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api'
};

// environment.prod.ts
export const environment = {
  production: true,
  apiUrl: 'https://api.example.com'
};
```

## Angular Universal

Angular 10 SSR uses Angular Universal:

```bash
ng add @nguniversal/express-engine
```

## Upgrade Commands

```bash
ng update
ng update @angular/core @angular/cli
```
