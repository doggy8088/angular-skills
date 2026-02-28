---
name: angular-tooling
description: Use Angular CLI v8 tooling and project conventions for setup, code generation, testing, builds, linting, and release preparation in NgModule-based applications.
---

# Angular Tooling

Use Angular CLI v8 commands and configuration patterns for day-to-day Angular 8 development.

## Project Setup

### Create a New Angular 8 Project

```bash
# Create project (interactive prompts for routing and stylesheet format)
ng new my-app

# Explicit options
ng new my-app --routing --style=scss

# Skip package install
ng new my-app --skip-install

# Skip spec files
ng new my-app --skip-tests
```

### Typical Angular 8 Project Structure

```
my-app/
├── e2e/
│   ├── src/
│   │   ├── app.e2e-spec.ts
│   │   └── app.po.ts
│   └── protractor.conf.js
├── src/
│   ├── app/
│   │   ├── app-routing.module.ts
│   │   ├── app.component.html
│   │   ├── app.component.ts
│   │   └── app.module.ts
│   ├── assets/
│   ├── environments/
│   │   ├── environment.prod.ts
│   │   └── environment.ts
│   ├── index.html
│   ├── main.ts
│   ├── polyfills.ts
│   ├── styles.scss
│   └── test.ts
├── angular.json
├── package.json
├── tsconfig.app.json
├── tsconfig.json
└── tsconfig.spec.json
```

## Code Generation with Angular CLI v8

### Feature Module and Component

```bash
# Generate a feature module with routing
ng g module features/users --routing

# Generate components in that module
ng g component features/users/user-list
ng g component features/users/user-detail
```

### Core Building Blocks

```bash
# Service
ng g service core/api

# Directive
ng g directive shared/highlight

# Pipe
ng g pipe shared/date-label

# Guard (class-based)
ng g guard auth/auth

# HTTP interceptor (class-based)
ng g interceptor core/auth

# Interface, enum, class
ng g interface models/user
ng g enum models/status
ng g class models/paged-response
```

### Useful Generation Flags

```bash
# Skip test files for generated artifact
ng g component shared/spinner --skip-tests

# Generate component without folder nesting
ng g component shared/icon --flat

# Preview changes without writing files
ng g service billing/invoice --dry-run
```

## Development Server

```bash
ng serve
ng serve --open
ng serve --port 4201
ng serve --host 0.0.0.0
ng serve --aot
```

## Build Commands

```bash
# Development build
ng build

# Production build (Angular 8 convention)
ng build --prod

# Production build with additional output insight
ng build --prod --source-map=false
ng build --prod --stats-json
```

Expected output location:

```
dist/my-app/
├── index.html
├── main.[hash].js
├── polyfills.[hash].js
├── runtime.[hash].js
└── styles.[hash].css
```

## Testing and Quality

### Unit Tests (Karma + Jasmine)

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
ng test --code-coverage
```

### End-to-End Tests (Protractor in CLI v8 projects)

```bash
ng e2e
```

### Linting (TSLint/Codelyzer in Angular 8)

```bash
ng lint
ng lint --fix
```

## `angular.json` Targets for Angular 8

Use builders commonly found in CLI v8 workspaces:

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
            "assets": [
              "src/favicon.ico",
              "src/assets"
            ],
            "styles": [
              "src/styles.scss"
            ],
            "scripts": []
          },
          "configurations": {
            "production": {
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
                }
              ],
              "optimization": true,
              "outputHashing": "all",
              "sourceMap": false,
              "extractCss": true,
              "namedChunks": false,
              "aot": true,
              "extractLicenses": true,
              "vendorChunk": false,
              "buildOptimizer": true
            }
          }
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
        "e2e": {
          "builder": "@angular-devkit/build-angular:protractor"
        }
      }
    }
  }
}
```

## Environment Configuration

```typescript
// src/environments/environment.ts
export const environment = {
  production: false,
  apiBaseUrl: 'http://localhost:3000/api'
};

// src/environments/environment.prod.ts
export const environment = {
  production: true,
  apiBaseUrl: 'https://api.example.com'
};
```

## Common `ng add` Workflows Compatible with Angular 8

```bash
ng add @angular/material
ng add @angular/pwa
ng add @angular/localize
ng add @ngrx/store
```

## Updating Dependencies

```bash
# Inspect available updates
ng update

# Update Angular packages
ng update @angular/cli @angular/core

# Update with explicit migration execution
ng update @angular/cli @angular/core --force
```

## Build Analysis

```bash
# Emit webpack stats file
ng build --prod --stats-json

# Analyze bundle composition
npx webpack-bundle-analyzer dist/my-app/stats.json
```

For broader patterns and team-level conventions, see [references/tooling-patterns.md](references/tooling-patterns.md).
