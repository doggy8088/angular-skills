---
name: angular-tooling
description: Use Angular CLI tooling effectively in Angular 9 projects. Use for NgModule-oriented setup, code generation, build/test/lint commands, and angular.json configuration with Angular 9 builders.
---

# Angular Tooling (Angular 9)

Use Angular CLI with NgModule-first workflows.  
Use Angular CLI v9 builders and `angular.json` targets directly.

## Project Setup

### Create New Angular 9 Project

```bash
# Use Angular CLI v9 explicitly
npx @angular/cli@9 new my-app --routing --style=scss

# If CLI v9 is already installed globally
ng new my-app --routing --style=scss
ng new my-app --skip-tests
```

## Angular 9 Project Structure

```
my-app/
├── src/
│   ├── app/
│   │   ├── app.module.ts
│   │   ├── app-routing.module.ts
│   │   └── app.component.ts
│   ├── assets/
│   ├── environments/
│   │   ├── environment.ts
│   │   └── environment.prod.ts
│   ├── index.html
│   ├── main.ts
│   ├── polyfills.ts
│   └── styles.scss
├── angular.json
├── package.json
├── tsconfig.json
└── tslint.json
```

## Code Generation (NgModule-oriented)

### Modules and Components

```bash
ng generate module features/orders --routing
ng g m shared/ui

# Declare component in a module
ng g c features/orders/order-list --module features/orders/orders.module
ng g c shared/ui/button --module shared/ui.module
```

### Services and Other Schematics

```bash
ng g s core/services/auth
ng g guard core/guards/auth
ng g interceptor core/interceptors/auth
ng g pipe shared/pipes/truncate
ng g directive shared/directives/highlight
```

## Development Server

```bash
ng serve
ng serve --open
ng serve --port 4201
ng serve --host 0.0.0.0
```

## Building

```bash
# Development build
ng build

# Production build (Angular 9 style)
ng build --prod
# Equivalent:
ng build --configuration=production
```

Typical output:
```
dist/my-app/
├── index.html
├── runtime.*.js
├── main-es2015.*.js
├── main-es5.*.js
├── polyfills-es2015.*.js
├── polyfills-es5.*.js
└── styles.*.css
```

## Testing and Linting

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
ng test --code-coverage

ng lint

# If e2e is configured (Protractor in many Angular 9 projects)
ng e2e
```

## angular.json Builders (Angular 9-safe)

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:browser",
          "options": {
            "outputPath": "dist/my-app",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "tsconfig.app.json",
            "assets": ["src/favicon.ico", "src/assets"],
            "styles": ["src/styles.scss"],
            "scripts": []
          }
        },
        "serve": {
          "builder": "@angular-devkit/build-angular:dev-server",
          "options": {
            "browserTarget": "my-app:build"
          }
        },
        "test": {
          "builder": "@angular-devkit/build-angular:karma",
          "options": {
            "main": "src/test.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "tsconfig.spec.json",
            "karmaConfig": "karma.conf.js"
          }
        },
        "lint": {
          "builder": "@angular-devkit/build-angular:tslint",
          "options": {
            "tsConfig": ["tsconfig.app.json", "tsconfig.spec.json"],
            "exclude": ["**/node_modules/**"]
          }
        }
      }
    }
  }
}
```

## Environment File Replacements

```json
{
  "configurations": {
    "production": {
      "fileReplacements": [
        {
          "replace": "src/environments/environment.ts",
          "with": "src/environments/environment.prod.ts"
        }
      ]
    }
  }
}
```

## Adding Libraries

```bash
ng add @angular/material
ng add @angular/pwa
ng add @angular/localize
ng add @nguniversal/express-engine
```

## Updates and Bundle Analysis

```bash
ng update
ng update @angular/core @angular/cli

ng build --prod --stats-json
npx webpack-bundle-analyzer dist/my-app/stats.json
```

For advanced CLI patterns, see [references/tooling-patterns.md](references/tooling-patterns.md).





