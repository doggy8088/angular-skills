---
name: angular-ssr
description: Implement server-side rendering in Angular 9 with Angular Universal (@nguniversal/express-engine). Use for Universal setup, Express rendering, prerendering routes, and SSR-safe browser API handling.
---

# Angular SSR (Angular 9 + Angular Universal)

For Angular 9, SSR uses Angular Universal with `@nguniversal/express-engine`, not the hydration package introduced in later Angular releases.

## Setup

### Add SSR to an Existing Angular 9 Project

```bash
ng add @nguniversal/express-engine
```

This adds/updates:
- `server.ts` (Express host)
- `src/main.server.ts` (server bootstrap export)
- `src/app/app.server.module.ts` (server NgModule)
- `tsconfig.server.json`
- `angular.json` server + prerender targets
- `package.json` scripts such as `dev:ssr`, `serve:ssr`, `build:ssr`, and `prerender`

## Typical Project Structure

```
src/
├── app/
│   ├── app.module.ts
│   ├── app.server.module.ts
│   └── app-routing.module.ts
├── main.ts
├── main.server.ts
server.ts
```

## Server Module (NgModule Workflow)

```typescript
// src/app/app.server.module.ts
import { NgModule } from '@angular/core';
import { ServerModule } from '@angular/platform-server';
import { ModuleMapLoaderModule } from '@nguniversal/module-map-ngfactory-loader';

import { AppModule } from './app.module';
import { AppComponent } from './app.component';

@NgModule({
  imports: [
    AppModule,
    ServerModule,
    ModuleMapLoaderModule
  ],
  bootstrap: [AppComponent]
})
export class AppServerModule {}
```

```typescript
// src/main.server.ts
export { AppServerModule } from './app/app.server.module';
```

## Express Server

```typescript
// server.ts
import 'zone.js/dist/zone-node';

import * as express from 'express';
import { existsSync } from 'fs';
import { join } from 'path';

import { ngExpressEngine } from '@nguniversal/express-engine';
import { AppServerModule } from './src/main.server';

export function app(): express.Express {
  const server = express();
  const distFolder = join(process.cwd(), 'dist/my-app/browser');
  const indexHtml = existsSync(join(distFolder, 'index.original.html')) ? 'index.original.html' : 'index';

  server.engine('html', ngExpressEngine({
    bootstrap: AppServerModule
  }));

  server.set('view engine', 'html');
  server.set('views', distFolder);

  server.get('*.*', express.static(distFolder, {
    maxAge: '1y'
  }));

  server.get('*', function (req, res) {
    res.render(indexHtml, { req: req });
  });

  return server;
}

function run(): void {
  const port = process.env.PORT || 4000;
  const server = app();
  server.listen(port, function () {
    console.log('Node Express server listening on http://localhost:' + port);
  });
}

run();
```

## Browser-only Code in SSR

```typescript
import { isPlatformBrowser } from '@angular/common';
import { Component, Inject, OnInit, PLATFORM_ID } from '@angular/core';

@Component({
  selector: 'app-dashboard',
  template: '<p>Dashboard</p>'
})
export class DashboardComponent implements OnInit {
  constructor(@Inject(PLATFORM_ID) private readonly platformId: Object) {}

  ngOnInit(): void {
    if (isPlatformBrowser(this.platformId)) {
      window.localStorage.setItem('visited', 'true');
    }
  }
}
```

## HTTP State Transfer (Avoid Duplicate Calls)

```typescript
import { Inject, Injectable, PLATFORM_ID } from '@angular/core';
import { isPlatformServer } from '@angular/common';
import { HttpClient } from '@angular/common/http';
import { makeStateKey, TransferState } from '@angular/platform-browser';
import { Observable, of } from 'rxjs';
import { tap } from 'rxjs/operators';

const USERS_KEY = makeStateKey<any[]>('users');

@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(
    private readonly http: HttpClient,
    private readonly transferState: TransferState,
    @Inject(PLATFORM_ID) private readonly platformId: Object
  ) {}

  getUsers(): Observable<any[]> {
    if (this.transferState.hasKey(USERS_KEY)) {
      const cached = this.transferState.get<any[]>(USERS_KEY, []);
      this.transferState.remove(USERS_KEY);
      return of(cached);
    }

    return this.http.get<any[]>('/api/users').pipe(
      tap(users => {
        if (isPlatformServer(this.platformId)) {
          this.transferState.set(USERS_KEY, users);
        }
      })
    );
  }
}
```

## Prerendering in Angular 9

Use the Universal prerender builder in `angular.json`:

```json
{
  "architect": {
    "prerender": {
      "builder": "@nguniversal/builders:prerender",
      "options": {
        "browserTarget": "my-app:build:production",
        "serverTarget": "my-app:server:production",
        "routes": ["/", "/about", "/products"]
      }
    }
  }
}
```

Run prerender:

```bash
npm run prerender
```

## Build and Run

```bash
# Local development (browser + server watch)
npm run dev:ssr

# Production bundles
npm run build:ssr

# Run built SSR server
npm run serve:ssr
# or: node dist/my-app/server/main.js
```

For advanced patterns, see [references/ssr-patterns.md](references/ssr-patterns.md).





