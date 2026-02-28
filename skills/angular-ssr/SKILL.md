---
name: angular-ssr
description: Implement server-side rendering in Angular 12 using Angular Universal (@nguniversal/express-engine). Use for SSR setup, server builds, and browser-safe code patterns.
---

# Angular SSR (Angular 12 Universal)

Implement server-side rendering with Angular Universal for Angular 12 projects.

## Compatibility Guardrails

- Target runtime: **Angular 12.x**
- Use `@nguniversal/express-engine` for SSR.
- Hydration and incremental hydration APIs from newer Angular versions are out-of-scope.

## Setup

### Add Universal to Existing Project

```bash
ng add @nguniversal/express-engine
```

This adds:

- Universal dependencies
- `server.ts` Express host
- `src/main.server.ts` server entry point
- `src/app/app.server.module.ts` server module
- SSR targets in `angular.json`

### Project Structure

```
src/
├── app/
│   ├── app.module.ts
│   ├── app.server.module.ts
│   └── app-routing.module.ts
├── main.ts
└── main.server.ts
server.ts
```

## Server Module Configuration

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

## Express Server

```typescript
import 'zone.js/dist/zone-node';
import * as express from 'express';
import { join } from 'path';
import { existsSync } from 'fs';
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

Guard direct DOM access with platform checks:

```typescript
import { Inject, PLATFORM_ID } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

constructor(@Inject(PLATFORM_ID) private platformId: Object) {}

ngOnInit(): void {
  if (isPlatformBrowser(this.platformId)) {
    localStorage.setItem('visited', 'true');
  }
}
```

## TransferState for HTTP Data

```typescript
const USERS_KEY = makeStateKey<User[]>('users');

getUsers(): Observable<User[]> {
  if (this.transferState.hasKey(USERS_KEY)) {
    const cached = this.transferState.get<User[]>(USERS_KEY, []);
    this.transferState.remove(USERS_KEY);
    return of(cached);
  }

  return this.http.get<User[]>('/api/users').pipe(
    tap(users => {
      if (isPlatformServer(this.platformId)) {
        this.transferState.set(USERS_KEY, users);
      }
    })
  );
}
```

## Build and Run

```bash
# Build browser + server bundles
npm run build:ssr

# Run SSR server
npm run serve:ssr

# Direct node startup (production)
node dist/my-app/server/main.js
```

For Angular 12, keep SSR implementations Universal-first and avoid newer SSR package guidance.
