---
name: angular-ssr
description: Implement server-side rendering in Angular 13 using Angular Universal (@nguniversal/express-engine), including server.ts/main.server.ts/AppServerModule flow and TransferState best practices.
---

# Angular SSR (Angular 13 Universal)

Implement SSR in Angular 13 with Angular Universal and Express.

## Angular 13 Scope

This guide targets **Angular 13.x** NgModule applications using Angular Universal.

### Do Not Use for Angular 13 SSR

- `@angular/ssr`
- `RenderMode`, server route config APIs, or `provideServerRendering`
- Hydration-focused APIs such as `provideClientHydration`
- Incremental hydration / hydration triggers / `@defer`-based hydration guidance

## Setup

### Add Universal to an Existing Angular 13 Project

```bash
ng add @nguniversal/express-engine
```

This adds or updates:

- `server.ts` (Node/Express SSR host)
- `src/main.server.ts` (server entry)
- `src/app/app.server.module.ts` (server NgModule)
- `tsconfig.server.json`
- npm scripts such as `build:ssr`, `serve:ssr`, and `prerender`

## Universal Request Flow

Angular 13 Universal follows this path:

1. `server.ts` receives the HTTP request.
2. `ngExpressEngine` renders Angular using `AppServerModule`.
3. `main.server.ts` exports `AppServerModule`.
4. `AppServerModule` imports `AppModule` + `ServerModule` and renders HTML on the server.

### `src/app/app.server.module.ts`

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

### `src/main.server.ts`

```typescript
export { AppServerModule } from './app/app.server.module';
```

### `server.ts` (Express Engine)

```typescript
import 'zone.js/node';

import { APP_BASE_HREF } from '@angular/common';
import { ngExpressEngine } from '@nguniversal/express-engine';
import * as express from 'express';
import { existsSync } from 'fs';
import { join } from 'path';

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
    res.render(indexHtml, {
      req,
      providers: [{ provide: APP_BASE_HREF, useValue: req.baseUrl }],
    });
  });

  return server;
}
```

## TransferState and Universal Data Fetching

### HTTP Transfer Cache

Avoid duplicate HTTP calls after client bootstrap by using Universal transfer cache modules.

```typescript
import { NgModule } from '@angular/core';
import { HttpClientModule } from '@angular/common/http';
import { BrowserModule } from '@angular/platform-browser';
import { TransferHttpCacheModule } from '@nguniversal/common';

@NgModule({
  imports: [
    BrowserModule.withServerTransition({ appId: 'serverApp' }),
    HttpClientModule,
    TransferHttpCacheModule,
  ],
})
export class AppModule {}
```

### Manual `TransferState`

```typescript
import { Inject, Injectable, PLATFORM_ID } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { isPlatformServer } from '@angular/common';
import { TransferState, makeStateKey } from '@angular/platform-browser';
import { Observable, of } from 'rxjs';
import { tap } from 'rxjs/operators';

const PRODUCTS_KEY = makeStateKey<Product[]>('products');

@Injectable({ providedIn: 'root' })
export class ProductService {
  constructor(
    private readonly http: HttpClient,
    private readonly transferState: TransferState,
    @Inject(PLATFORM_ID) private readonly platformId: Object
  ) {}

  getProducts(): Observable<Product[]> {
    const cached = this.transferState.get(PRODUCTS_KEY, null as Product[] | null);
    if (cached) {
      this.transferState.remove(PRODUCTS_KEY);
      return of(cached);
    }

    return this.http.get<Product[]>('/api/products').pipe(
      tap((products) => {
        if (isPlatformServer(this.platformId)) {
          this.transferState.set(PRODUCTS_KEY, products);
        }
      })
    );
  }
}
```

## Universal Best Practices (Angular 13)

- Guard browser-only APIs (`window`, `document`, `localStorage`) with platform checks.
- Keep constructors side-effect free; run browser-only logic in lifecycle hooks with platform guards.
- Prefer HTTP calls that can run on both server and browser (or proxy API requests through Express).
- Cache and transfer initial page data with `TransferState`.
- Use `npm run prerender` for static routes when SEO pages do not need per-request personalization.

## Build and Run

```bash
npm run build:ssr
npm run serve:ssr
```

Production server entry is typically:

```bash
node dist/my-app/server/main.js
```

For advanced patterns, see [references/ssr-patterns.md](references/ssr-patterns.md).
