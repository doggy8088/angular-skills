---
name: angular-tooling
description: Use Angular CLI and project tooling patterns for Angular 11 NgModule-based applications. Use for project setup, code generation, build/test workflows, and angular.json configuration. Triggers on creating Angular 11 projects, generating modules/components/services, configuring builders, or setting up Angular Universal.
---

# Angular Tooling

Use Angular CLI and development tools for Angular 11 projects.

## Project Setup

### Create New Project

```bash
# Create a new Angular 11 project (NgModule-based)
ng new my-app

# With common options
ng new my-app --routing --style=scss

# Skip tests
ng new my-app --skip-tests

# Minimal setup
ng new my-app --minimal --inline-style --inline-template
```

### Project Structure

```text
my-app/
├── src/
│   ├── app/
│   │   ├── app.component.ts
│   │   ├── app.module.ts
│   │   └── app-routing.module.ts
│   ├── assets/
│   ├── environments/
│   ├── index.html
│   ├── main.ts
│   ├── polyfills.ts
│   └── styles.scss
├── angular.json
├── package.json
├── tsconfig.json
└── tsconfig.app.json
```

## Code Generation

### Modules and Components

```bash
# Generate feature module with routing
ng g module features/user --routing

# Generate components
ng g c features/user/user-profile
ng g c shared/button --inline-template --inline-style
ng g c features/dashboard --skip-tests

# Flat component (no folder)
ng g c shared/icon --flat

# Dry run (preview)
ng g c features/checkout --dry-run
```

### Services and Other Schematics

```bash
# Service
ng g service services/auth
ng g s services/user

# Directive
ng g directive directives/highlight

# Pipe
ng g pipe pipes/truncate

# Guard (class-based)
ng g guard guards/auth

# Interceptor (class-based)
ng g interceptor interceptors/auth

# Interface / enum / class
ng g interface models/user
ng g enum models/status
ng g class models/product
```

## Development Server

```bash
# Start dev server
ng serve
ng s

# With options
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
ng build --prod
# or
ng build --configuration=production
```

### Build Output

```text
dist/my-app/
├── index.html
├── main-[hash].js
├── polyfills-[hash].js
├── runtime-[hash].js
└── styles-[hash].css
```

## Testing

### Unit Tests (Jasmine + Karma)

```bash
# Run tests
ng test
ng t

# Single run (CI)
ng test --watch=false --browsers=ChromeHeadless

# With coverage
ng test --code-coverage
```

### E2E Tests

```bash
# Run e2e (if configured)
ng e2e
```

## Linting

```bash
# Run linter (if lint target is configured)
ng lint

# Fix auto-fixable issues
ng lint --fix
```

## Configuration

### angular.json Key Sections (Angular 11)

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
              "namedChunks": false,
              "aot": true,
              "extractLicenses": true,
              "vendorChunk": false,
              "buildOptimizer": true
            }
          }
        },
        "serve": {
          "builder": "@angular-devkit/build-angular:dev-server",
          "options": {
            "browserTarget": "my-app:build"
          },
          "configurations": {
            "production": {
              "browserTarget": "my-app:build:production"
            }
          }
        }
      }
    }
  }
}
```

### Environment Configuration

```typescript
// src/environments/environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
};

// src/environments/environment.prod.ts
export const environment = {
  production: true,
  apiUrl: 'https://api.example.com',
};
```

## Adding Libraries

### Angular Libraries

```bash
# Add Angular Material
ng add @angular/material

# Add Angular PWA
ng add @angular/pwa

# Add Angular Universal SSR
ng add @nguniversal/express-engine

# Add Angular Localize
ng add @angular/localize
```

### Third-Party Libraries

```bash
# Install and configure
npm install @ngrx/store

# Libraries with schematics
ng add @ngrx/store
```

## Update Angular

```bash
# Check for updates
ng update

# Update Angular core and CLI within v11
ng update @angular/core@11 @angular/cli@11

# Force update (skip peer dependency checks)
ng update @angular/core@11 @angular/cli@11 --force
```

## Performance Analysis

```bash
# Build with stats
ng build --prod --stats-json

# Analyze bundle
npx webpack-bundle-analyzer dist/my-app/stats.json
```

For advanced configuration, see [references/tooling-patterns.md](references/tooling-patterns.md).
