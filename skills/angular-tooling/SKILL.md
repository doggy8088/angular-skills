---
name: angular-tooling
description: Use Angular CLI and configuration tooling for Angular 13 projects. Focus on NgModule-based defaults, Angular 13 builders in angular.json, and Angular 13-safe generation/build/test commands. Don't use for Nx/custom webpack or v20+ standalone-default workflows.
---

# Angular Tooling (Angular 13)

Use this skill for Angular 13 CLI-era projects, which are NgModule-based by default.

## Angular 13 project defaults

Typical app structure from `ng new`:

```
src/app/app.module.ts
src/app/app-routing.module.ts (if --routing)
src/main.ts (bootstraps AppModule)
src/assets/
```

Angular 13 does **not** assume standalone components by default.

### Create a project (Angular 13-safe)

```bash
ng new my-app
ng new my-app --routing --style=scss
ng new my-app --skip-tests
```

## Common Angular 13 CLI commands

```bash
ng serve
ng build
ng build --configuration production
ng test
ng test --watch=false --browsers=ChromeHeadless
ng generate component features/user-profile
ng generate service core/auth
ng generate module features/orders --routing
```

## angular.json builders for Angular 13

Use Angular DevKit builders used in Angular 13:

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
        "extract-i18n": {
          "builder": "@angular-devkit/build-angular:extract-i18n"
        }
      }
    }
  }
}
```

## NgModule-era generation patterns

Angular 13 generation assumes modules/classes as the default architecture.

```bash
ng g module features/admin --routing
ng g component features/admin/users
ng g service features/admin/users
ng g guard core/auth
ng g interceptor core/api
```

Use `app.module.ts` (or feature modules) to declare/import components and modules.

## Environment file replacements (Angular 13-safe)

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

## Do not use in Angular 13

Avoid v20+ assumptions in Angular 13 projects:

- Standalone-default project structure (`app.config.ts`, `app.routes.ts`, `bootstrapApplication`)
- `@angular-devkit/build-angular:application` builder guidance
- `@angular/build:*` builder guidance
- `public/` as the default static asset root (Angular 13 defaults to `src/assets`)
- Functional guard/interceptor defaults presented as Angular 13 defaults

Prefer NgModule-based patterns and Angular DevKit builders shown above.
