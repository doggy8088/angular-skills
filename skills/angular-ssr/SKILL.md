---
name: angular-ssr
description: Implement server-side rendering in Angular 11 using Angular Universal (@nguniversal/express-engine). Use for SSR setup, prerendering static routes, and making browser-only code safe on the server. Triggers on Universal setup, SSR build/serve commands, prerender configuration, or SSR runtime errors.
---

# Angular SSR

Implement server-side rendering in Angular 11 using Angular Universal.

## Setup

### Add SSR to Existing Project

```bash
ng add @nguniversal/express-engine
```

This adds:
- `server.ts` - Express server host
- `src/main.server.ts` - Server entry point
- `src/app/app.server.module.ts` - Server NgModule
- `tsconfig.server.json` - TypeScript config for server bundle
- SSR/prerender targets in `angular.json` and scripts in `package.json`

### Project Structure

```text
src/
├── app/
│   ├── app.module.ts
│   ├── app-routing.module.ts
│   ├── app.component.ts
│   └── app.server.module.ts
├── main.ts
└── main.server.ts
server.ts
```

## Configuration

### app.server.module.ts

```typescript
import { NgModule } from '@angular/core';
import { ServerModule } from '@angular/platform-server';

import { AppModule } from './app.module';
import { AppComponent } from './app.component';

@NgModule({
  imports: [AppModule, ServerModule],
  bootstrap: [AppComponent],
})
export class AppServerModule {}
```

### main.server.ts

```typescript
export { AppServerModule } from './app/app.server.module';
```

### server.ts

```typescript
import 'zone.js/dist/zone-node';

import * as express from 'express';
import { existsSync } from 'fs';
import { join } from 'path';
import { ngExpressEngine } from '@nguniversal/express-engine';

import { AppServerModule } from './src/main.server';

export function app(): express.Express {
  const server = express();
  const distFolder = join(process.cwd(), 'dist/my-app/browser');
  const indexHtml = existsSync(join(distFolder, 'index.original.html'))
    ? 'index.original.html'
    : 'index';

  server.engine('html', ngExpressEngine({ bootstrap: AppServerModule }));
  server.set('view engine', 'html');
  server.set('views', distFolder);

  server.get('*.*', express.static(distFolder, { maxAge: '1y' }));

  server.get('*', (req, res) => {
    res.render(indexHtml, { req });
  });

  return server;
}
```

## Browser-Only Code

### Platform Detection

```typescript
import { Inject, PLATFORM_ID } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

constructor(@Inject(PLATFORM_ID) private platformId: Object) {}

ngOnInit(): void {
  if (isPlatformBrowser(this.platformId)) {
    window.addEventListener('scroll', this.onScroll);
  }
}
```

### Inject Browser APIs Safely

```typescript
import { InjectionToken, FactoryProvider, PLATFORM_ID } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

export const WINDOW = new InjectionToken<Window | null>('Window');

export const WINDOW_PROVIDER: FactoryProvider = {
  provide: WINDOW,
  useFactory: (platformId: Object) =>
    isPlatformBrowser(platformId) ? window : null,
  deps: [PLATFORM_ID],
};
```

## Prerendering

### Build Static Routes

```bash
npm run prerender
```

### angular.json prerender target

```json
{
  "prerender": {
    "builder": "@nguniversal/builders:prerender",
    "options": {
      "browserTarget": "my-app:build:production",
      "serverTarget": "my-app:server:production",
      "routes": ["/", "/about", "/contact"]
    }
  }
}
```

Use prerender for static content pages and full SSR for dynamic routes.

## HTTP Caching

### TransferState Modules

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule, BrowserTransferStateModule } from '@angular/platform-browser';

@NgModule({
  imports: [
    BrowserModule.withServerTransition({ appId: 'serverApp' }),
    BrowserTransferStateModule,
  ],
})
export class AppModule {}

// app.server.module.ts
import { NgModule } from '@angular/core';
import { ServerModule, ServerTransferStateModule } from '@angular/platform-server';
import { AppModule } from './app.module';
import { AppComponent } from './app.component';

@NgModule({
  imports: [AppModule, ServerModule, ServerTransferStateModule],
  bootstrap: [AppComponent],
})
export class AppServerModule {}
```

## Build and Deploy

### Build Commands

```bash
npm run build:ssr
```

### Run SSR Server

```bash
# Development SSR (watch mode)
npm run dev:ssr

# Serve built SSR output
npm run serve:ssr

# Production
node dist/my-app/server/main.js
```

### Output Structure

```text
dist/my-app/
├── browser/
└── server/
   └── main.js
```

For advanced patterns, see [references/ssr-patterns.md](references/ssr-patterns.md).
