---
name: angular-ssr
description: Implement SSR in Angular 15 with Angular Universal. Use for @nguniversal/express-engine setup, AppServerModule, server.ts with ngExpressEngine, and TransferState basics.
---

# Angular SSR (Angular 15 / Universal)

Implement server-side rendering in Angular 15 with Angular Universal.

## Setup

### Add SSR to Existing Project

```bash
ng add @nguniversal/express-engine
```

This adds Universal builders and the standard server files (`server.ts`, `src/main.server.ts`, `src/app/app.server.module.ts`).

## Core Angular 15 Universal Files

### AppServerModule

```typescript
// src/app/app.server.module.ts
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
// src/main.server.ts
export { AppServerModule } from './app/app.server.module';
```

### server.ts with ngExpressEngine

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

function run(): void {
  const port = process.env['PORT'] || 4000;
  const server = app();
  server.listen(port, () => {
    console.log(`Node Express server listening on http://localhost:${port}`);
  });
}

run();
```

Replace `my-app` with your Angular project name in `dist/my-app/browser`.

## TransferState Basics

Use `TransferState` to pass server-fetched data to the browser and avoid duplicate HTTP calls.

```typescript
import { Inject, Injectable, PLATFORM_ID } from '@angular/core';
import { isPlatformServer } from '@angular/common';
import { HttpClient } from '@angular/common/http';
import { makeStateKey, TransferState } from '@angular/platform-browser';
import { Observable, of } from 'rxjs';
import { tap } from 'rxjs/operators';

const PRODUCTS_KEY = makeStateKey<Product[]>('products');

@Injectable({ providedIn: 'root' })
export class ProductService {
  constructor(
    private readonly http: HttpClient,
    private readonly transferState: TransferState,
    @Inject(PLATFORM_ID) private readonly platformId: object
  ) {}

  getProducts(): Observable<Product[]> {
    const cached = this.transferState.get<Product[] | null>(PRODUCTS_KEY, null);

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

## Browser-Only APIs in SSR

Guard browser-only code with platform checks.

```typescript
import { Inject, PLATFORM_ID } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

constructor(@Inject(PLATFORM_ID) private readonly platformId: object) {}

ngOnInit(): void {
  if (isPlatformBrowser(this.platformId)) {
    window.addEventListener('scroll', this.onScroll);
  }
}
```

## Prerendering in Angular 15

Use Universal prerender builder for static routes.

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

## Build and Run

```bash
# Build browser + server bundles
npm run build:ssr

# Serve SSR app
npm run serve:ssr

# Optional static prerender
npm run prerender
```

For advanced patterns, see [references/ssr-patterns.md](references/ssr-patterns.md).
