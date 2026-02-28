---
name: angular-ssr
description: Implement server-side rendering in Angular 10 using Angular Universal and @nguniversal/express-engine.
---

# Angular SSR (Angular 10 + Angular Universal)

Use Angular Universal in Angular 10. Do not use hydration APIs from later Angular versions.

## Setup

```bash
ng add @nguniversal/express-engine
```

This adds `main.server.ts`, `app.server.module.ts`, `server.ts`, and server/prerender targets.

## Server Module

```typescript
// app.server.module.ts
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
// main.server.ts
export { AppServerModule } from './app/app.server.module';
```

## Express Server

```typescript
import 'zone.js/dist/zone-node';
import * as express from 'express';
import { join } from 'path';
import { ngExpressEngine } from '@nguniversal/express-engine';
import { AppServerModule } from './src/main.server';

const app = express();
const distFolder = join(process.cwd(), 'dist/my-app/browser');

app.engine('html', ngExpressEngine({ bootstrap: AppServerModule }));
app.set('view engine', 'html');
app.set('views', distFolder);

app.get('*.*', express.static(distFolder, { maxAge: '1y' }));
app.get('*', (req, res) => {
  res.render('index', { req });
});
```

## Browser-only APIs

```typescript
export class ChartComponent implements AfterViewInit {
  constructor(@Inject(PLATFORM_ID) private platformId: Object) {}

  ngAfterViewInit(): void {
    if (isPlatformBrowser(this.platformId)) {
      // browser-only logic
      this.initChart();
    }
  }
}
```

## TransferState Pattern

Use `TransferState` for payloads rendered on server and consumed on browser to avoid duplicate requests.

## Commands

```bash
npm run dev:ssr
npm run build:ssr
npm run serve:ssr
npm run prerender
```
