---
name: angular-ssr
description: Implement server-side rendering and hydration in Angular v17 using @angular/ssr. Use for SSR setup, hydration with provideClientHydration(), prerendering static routes, and writing browser-safe code.
---

# Angular SSR

Use Angular 17 SSR for improved first paint, SEO, and predictable hydration behavior.

## Setup

```bash
ng add @angular/ssr
```

This adds server bootstrap files and updates the build targets for browser/server output.

## Browser Hydration

```typescript
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideClientHydration, withEventReplay } from '@angular/platform-browser';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideClientHydration(withEventReplay()),
  ],
};
```

## Server Configuration

```typescript
// app.config.server.ts
import { ApplicationConfig, mergeApplicationConfig } from '@angular/core';
import { provideServerRendering } from '@angular/platform-server';
import { appConfig } from './app.config';

const serverConfig: ApplicationConfig = {
  providers: [provideServerRendering()],
};

export const config = mergeApplicationConfig(appConfig, serverConfig);
```

## Prerender Static Routes

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "prerender": {
          "options": {
            "routesFile": "routes.txt"
          }
        }
      }
    }
  }
}
```

`routes.txt` example:

```text
/
/about
/contact
/blog
```

## Deferred Loading in Templates

Use `@defer` triggers that are compatible with Angular 17:

```typescript
@Component({
  standalone: true,
  selector: 'app-post-page',
  template: `
    @defer (on viewport) {
      <app-comments [postId]="postId" />
    } @placeholder {
      <p>Loading comments...</p>
    }

    @defer (on interaction) {
      <app-interactive-chart />
    }

    @defer (on idle) {
      <app-recommendations />
    }
  `,
})
export class PostPage {
  postId = 'abc123';
}
```

## Browser-Only Code Safety

```typescript
import { PLATFORM_ID, inject } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

platformId = inject(PLATFORM_ID);

savePreference() {
  if (isPlatformBrowser(this.platformId)) {
    localStorage.setItem('theme', 'dark');
  }
}
```

See [references/ssr-patterns.md](references/ssr-patterns.md) for debugging and SEO patterns.
