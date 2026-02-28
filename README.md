# Angular Skills

A collection of skills for AI-assisted Angular development. These skills provide coding agents such as Claude, Gemini, OpenCode, etc with Angular 16-compatible patterns, best practices, and code examples.

## Installation

Install all skills from this repository:

```bash
npx skills add analogjs/angular-skills
```

Or install individual skills:

```bash
npx skills add analogjs/angular-skills/skills/angular-component
npx skills add analogjs/angular-skills/skills/angular-signals
npx skills add analogjs/angular-skills/skills/angular-forms
# etc.
```

Give the GitHub repo a ⭐️!

## Available Skills

| Skill | Description |
|-------|-------------|
| [angular-component](skills/angular-component) | Standalone components with `@Input()`/`@Output()`, OnPush change detection, host bindings, content projection, and lifecycle hooks |
| [angular-di](skills/angular-di) | Dependency injection with `inject()`, injection tokens, provider configuration, and hierarchical DI patterns |
| [angular-directives](skills/angular-directives) | Attribute directives, structural directives for portals/overlays, and host directive composition |
| [angular-forms](skills/angular-forms) | Typed Reactive Forms with validation, field state management, and reactive patterns |
| [angular-http](skills/angular-http) | Data fetching with HttpClient, RxJS, and functional interceptors |
| [angular-routing](skills/angular-routing) | Routing with lazy loading, functional guards/resolvers, and ActivatedRoute patterns |
| [angular-signals](skills/angular-signals) | Reactive state with `signal()`, `computed()`, `effect()`, and RxJS interop |
| [angular-ssr](skills/angular-ssr) | Server-side rendering, hydration basics, prerendering, and browser-only code patterns |
| [angular-testing](skills/angular-testing) | Testing with TestBed, component harnesses, signal testing, and OnPush component testing |
| [angular-tooling](skills/angular-tooling) | Angular CLI commands, code generation, build configuration, and workspace setup |

## Skill Structure

Each skill follows the standard structure:

```
skills/
└── angular-{name}/
    ├── SKILL.md              # Main skill file with patterns and examples
    └── references/
        └── {name}-patterns.md  # Advanced patterns and additional examples
```

## Angular Version

These skills are used in this repository with **Angular 16** defaults:

- Standalone components with explicit `standalone: true`
- Decorator-based `@Input()` and `@Output()`
- Structural directives (`*ngIf`, `*ngFor`, `[ngSwitch]`)
- `inject()` for dependency injection and functional guards/interceptors
- Typed Reactive Forms from `@angular/forms`
- Signals limited to `signal()`, `computed()`, and `effect()`

### Angular 16 Guardrails (Do Not Generate)

- No `@if`, `@for`, `@switch`, or `@defer`
- No `input()`, `output()`, or `model()`
- No `linkedSignal()`, `resource()`, or `httpResource()`
- No imports from `@angular/forms/signals`
- If a skill example shows newer APIs, translate it to Angular 16-safe equivalents before generating code

## Key Patterns

### Components

```typescript
import { CommonModule } from '@angular/common';
import { ChangeDetectionStrategy, Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-user-card',
  standalone: true,
  imports: [CommonModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ name }}</h2>
    <p *ngIf="showEmail">{{ email }}</p>
  `,
})
export class UserCardComponent {
  @Input({ required: true }) name!: string;
  @Input() email = '';
  @Input() showEmail = false;
  @Output() selected = new EventEmitter<string>();
}
```

### Signals

```typescript
const count = signal(0);
const doubled = computed(() => count() * 2);

effect(() => {
  console.log('Count changed:', count());
});
```

### Dependency Injection

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private config = inject(APP_CONFIG);
}
```

### HTTP

```typescript
@Injectable({ providedIn: 'root' })
export class UserApiService {
  private http = inject(HttpClient);

  getUser(userId: string) {
    return this.http.get<User>(`/api/users/${userId}`);
  }
}
```

### Reactive Forms

```typescript
import { FormBuilder, Validators } from '@angular/forms';

private fb = inject(FormBuilder);

loginForm = this.fb.nonNullable.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', [Validators.required]],
});
```

## Contributing

Contributions are welcome! Please ensure any additions:

1. Target Angular 16-compatible patterns
2. Follow the existing skill structure
3. Include practical, working code examples
4. Do not introduce post-v16 APIs listed in **Angular 16 Guardrails (Do Not Generate)**

## Resources

- [Angular Documentation](https://angular.dev)
- [Angular AI Documentation](https://angular.dev/ai)
- [Skills.sh](https://skills.sh)

## License

MIT
