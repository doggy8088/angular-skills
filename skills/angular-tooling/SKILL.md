---
name: angular-tooling
description: Use Angular CLI tooling for Angular 12 projects. Use for project setup, code generation, build/test/lint commands, and angular.json configuration with Angular 12 builders.
---

# Angular Tooling (Angular 12)

Use Angular CLI commands and workspace configuration that match Angular 12 expectations.

## Compatibility Guardrails

- Target runtime: **Angular 12.x**
- Default app style: **NgModule-first**
- Use Angular CLI builders from `@angular-devkit/build-angular`.

## Project Setup

### Create New Project

```bash
ng new my-app --routing --style=scss
cd my-app
ng serve
```

### Project Structure

```
my-app/
├── src/
│   ├── app/
│   │   ├── app.module.ts
│   │   ├── app-routing.module.ts
│   │   ├── app.component.ts
│   │   └── app.component.html
│   ├── assets/
│   ├── environments/
│   │   ├── environment.ts
│   │   └── environment.prod.ts
│   ├── index.html
│   ├── main.ts
│   └── styles.scss
├── angular.json
├── package.json
└── tsconfig.json
```

## Code Generation

### Components and Modules

```bash
ng g c features/user-profile
ng g m features/admin --routing
ng g c features/admin/pages/dashboard
```

### Services and Other Schematics

```bash
ng g s core/services/auth
ng g guard core/guards/auth
ng g interceptor core/interceptors/api
ng g directive shared/directives/autofocus
ng g pipe shared/pipes/truncate
```

## Development Server

```bash
ng serve
ng serve --port 4201
ng serve --open
ng serve --host 0.0.0.0
```

## Building

### Development Build

```bash
ng build
```

### Production Build

```bash
ng build --configuration production
```

### Build Output

```
dist/my-app/
├── index.html
├── main.[hash].js
├── polyfills.[hash].js
├── runtime.[hash].js
└── styles.[hash].css
```

## Testing and Linting

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
ng test --code-coverage

ng lint
```

## Configuration

### angular.json Builders (Angular 12)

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
              "extractLicenses": true
            }
          }
        },
        "serve": {
          "builder": "@angular-devkit/build-angular:dev-server"
        },
        "test": {
          "builder": "@angular-devkit/build-angular:karma"
        }
      }
    }
  }
}
```

## Adding Libraries

```bash
ng add @angular/material
ng add @angular/pwa
ng add @nguniversal/express-engine
ng add @angular/localize
```

## Updating Within Angular 12 Line

```bash
ng update
ng update @angular/core@12 @angular/cli@12
```

## Bundle Analysis

```bash
ng build --configuration production --stats-json
npx webpack-bundle-analyzer dist/my-app/stats.json
```

For Angular 12 repos, keep tooling guidance centered on CLI + NgModule workflows.
