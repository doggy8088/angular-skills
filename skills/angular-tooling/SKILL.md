---
name: angular-tooling
description: Use Angular 14 CLI tooling in module-based projects for scaffolding, builds, tests, and configuration. Avoid post-v14 defaults and workflows.
---

# Angular 14 Tooling (CLI + NgModule Defaults)

This skill targets **Angular 14** with **module-based** project structure.

## Create a New Angular 14 Project

```bash
ng new my-app --routing --style=scss
```

Angular 14 defaults to `AppModule`-based setup.

## Typical Angular 14 Structure

```
my-app/
├── src/
│   ├── app/
│   │   ├── app.module.ts
│   │   ├── app-routing.module.ts
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   └── app.component.scss
│   ├── assets/
│   ├── environments/
│   │   ├── environment.ts
│   │   └── environment.prod.ts
│   ├── main.ts
│   └── styles.scss
├── angular.json
├── package.json
└── tsconfig.json
```

## Code Generation (Angular 14)

```bash
# Feature module with routing
ng generate module features/users --routing

# Component declared in nearest module
ng generate component features/users/user-list

# Service, guard, and pipe
ng generate service core/api
ng generate guard auth/auth
ng generate pipe shared/date-label
```

## Run, Build, Test

```bash
ng serve
ng serve --port 4201

ng build
ng build --configuration production

ng test
ng test --watch=false --browsers=ChromeHeadless
ng test --code-coverage

ng lint
```

## Angular 14 `angular.json` Builders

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
        }
      }
    }
  }
}
```

## Environment Replacements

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

## Common Adds for Angular 14

```bash
ng add @angular/material
ng add @angular/pwa
ng add @angular/localize
```

For SSR in Angular 14 projects, use Angular Universal setup from the SSR skill.
