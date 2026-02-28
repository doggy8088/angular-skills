# Angular SSR Patterns

## Table of Contents
- [Hydration Debugging](#hydration-debugging)
- [SEO Optimization](#seo-optimization)
- [Prerendering Routes](#prerendering-routes)
- [Deferred Content Loading](#deferred-content-loading)
- [Browser-Only Logic](#browser-only-logic)

## Hydration Debugging

### Avoid server/client mismatch values

```typescript
@Component({
  standalone: true,
  selector: 'app-clock',
  template: `<p>Current time: {{ currentTime() }}</p>`,
})
export class ClockComponent {
  currentTime = signal('');

  constructor() {
    afterNextRender(() => {
      this.currentTime.set(new Date().toLocaleTimeString());
    });
  }
}
```

### Skip hydration for unstable islands

```typescript
@Component({
  standalone: true,
  selector: 'app-page',
  template: `
    <section ngSkipHydration>
      <app-third-party-widget />
    </section>
  `,
})
export class PageComponent {}
```

## SEO Optimization

```typescript
@Injectable({ providedIn: 'root' })
export class SeoService {
  private title = inject(Title);
  private meta = inject(Meta);

  setPageMeta(config: { title: string; description: string }) {
    this.title.setTitle(config.title);
    this.meta.updateTag({ name: 'description', content: config.description });
    this.meta.updateTag({ property: 'og:title', content: config.title });
    this.meta.updateTag({ property: 'og:description', content: config.description });
  }
}
```

## Prerendering Routes

Provide static routes through a routes file:

```text
/
/about
/pricing
/blog
```

Configure the prerender target to read that file in `angular.json`:

```json
{
  "options": {
    "routesFile": "routes.txt"
  }
}
```

## Deferred Content Loading

Use Angular 17-compatible `@defer` triggers:

```typescript
@Component({
  standalone: true,
  selector: 'app-home-page',
  template: `
    @defer (on viewport) {
      <app-reviews />
    } @placeholder {
      <p>Loading reviews...</p>
    }

    @defer (on interaction) {
      <app-live-chat />
    }

    @defer (on idle) {
      <app-related-products />
    }
  `,
})
export class HomePageComponent {}
```

## Browser-Only Logic

```typescript
platformId = inject(PLATFORM_ID);

copyLink(url: string) {
  if (isPlatformBrowser(this.platformId)) {
    navigator.clipboard.writeText(url);
  }
}
```
