---
name: angular-ssr
description: Implement server-side rendering in Angular 16 using @angular/ssr with baseline hydration, browser/server guards, and TransferState-safe data patterns.
---

# Angular SSR (Angular 16)

Use Angular 16 SSR for fast first paint and SEO, then hydrate the server HTML in the browser.

## Setup

### Add SSR to an existing project

```bash
ng add @angular/ssr
```

Typical generated files include:
- `server.ts` (Node/Express host)
- `src/main.server.ts` (server bootstrap)
- `src/app/app.config.server.ts` (server providers)
- updates to `angular.json` for SSR/prerender targets

## Baseline Configuration

### Browser config with hydration

```typescript
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideClientHydration } from '@angular/platform-browser';
import { provideHttpClient } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(),
    provideClientHydration(),
  ],
};
```

### Server config

```typescript
// src/app/app.config.server.ts
import { ApplicationConfig, mergeApplicationConfig } from '@angular/core';
import { provideServerRendering } from '@angular/platform-server';
import { appConfig } from './app.config';

const serverConfig: ApplicationConfig = {
  providers: [provideServerRendering()],
};

export const config = mergeApplicationConfig(appConfig, serverConfig);
```

### Server bootstrap

```typescript
// src/main.server.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { config } from './app/app.config.server';

const bootstrap = () => bootstrapApplication(AppComponent, config);

export default bootstrap;
```

## Node Host (Generated Pattern)

```typescript
// server.ts
import { APP_BASE_HREF } from '@angular/common';
import { CommonEngine } from '@angular/ssr/node';
import express from 'express';
import { dirname, join, resolve } from 'node:path';
import { fileURLToPath } from 'node:url';
import bootstrap from './src/main.server';

const serverDistFolder = dirname(fileURLToPath(import.meta.url));
const browserDistFolder = resolve(serverDistFolder, '../browser');
const indexHtml = join(serverDistFolder, 'index.server.html');

const app = express();
const commonEngine = new CommonEngine();

app.get('*.*', express.static(browserDistFolder, { maxAge: '1y' }));

app.get('*', (req, res, next) => {
  commonEngine
    .render({
      bootstrap,
      documentFilePath: indexHtml,
      url: req.originalUrl,
      publicPath: browserDistFolder,
      providers: [{ provide: APP_BASE_HREF, useValue: req.baseUrl }],
    })
    .then(html => res.send(html))
    .catch(err => next(err));
});

app.listen(4000, () => {
  console.log('SSR server listening on http://localhost:4000');
});
```

## Browser-Only APIs (SSR-safe guards)

```typescript
import { PLATFORM_ID, inject } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

@Component({...})
export class ChartComponent {
  private platformId = inject(PLATFORM_ID);

  ngOnInit(): void {
    if (isPlatformBrowser(this.platformId)) {
      window.addEventListener('resize', this.onResize);
    }
  }

  private onResize = () => {
    // browser-only work
  };
}
```

## TransferState-Safe Data Fetching

Use `TransferState` to avoid duplicate HTTP work during hydration.

```typescript
import { Injectable, PLATFORM_ID, inject } from '@angular/core';
import { isPlatformServer } from '@angular/common';
import { HttpClient } from '@angular/common/http';
import { TransferState, makeStateKey } from '@angular/platform-browser';
import { Observable, of } from 'rxjs';
import { tap } from 'rxjs/operators';

const PRODUCTS_KEY = makeStateKey<Product[]>('products');

@Injectable({ providedIn: 'root' })
export class ProductsApi {
  private http = inject(HttpClient);
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);

  getProducts(): Observable<Product[]> {
    if (this.transferState.hasKey(PRODUCTS_KEY)) {
      const cached = this.transferState.get(PRODUCTS_KEY, []);
      this.transferState.remove(PRODUCTS_KEY);
      return of(cached);
    }

    return this.http.get<Product[]>('/api/products').pipe(
      tap(products => {
        if (isPlatformServer(this.platformId)) {
          this.transferState.set(PRODUCTS_KEY, products);
        }
      })
    );
  }
}
```

## Hydration-Safe Practices

- Keep server-rendered HTML deterministic (avoid random/time-based output in templates without transferring state).
- Guard all browser-only globals (`window`, `document`, `localStorage`) with platform checks.
- Avoid direct DOM manipulation in constructors; run browser-only logic after platform guard checks.
- Reuse server-fetched data via `TransferState` to prevent UI flicker and duplicate API calls.

## Build and Run

```bash
# Build browser + server bundles
ng build

# Run SSR server (project-specific script name may vary)
npm run serve:ssr

# Or run built server directly
node dist/<project-name>/server/server.mjs
```
