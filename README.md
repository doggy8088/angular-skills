# Angular Skills

A collection of skills for AI-assisted Angular development. These skills provide coding agents such as Claude, Gemini, OpenCode, etc with practical **Angular v17** patterns, best practices, and code examples.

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
| [angular-component](skills/angular-component) | Standalone components with signal inputs/outputs, OnPush change detection, host bindings, content projection, and lifecycle hooks |
| [angular-di](skills/angular-di) | Dependency injection with `inject()`, injection tokens, provider configuration, and hierarchical DI patterns |
| [angular-directives](skills/angular-directives) | Attribute directives, structural directives for portals/overlays, and host directive composition |
| [angular-forms](skills/angular-forms) | Reactive Forms with typed form models, validators, and dynamic form patterns |
| [angular-http](skills/angular-http) | Data fetching with `HttpClient`, RxJS streams, `toSignal()`, and functional interceptors |
| [angular-routing](skills/angular-routing) | Routing with lazy loading, functional guards/resolvers, and signal-based route parameters |
| [angular-signals](skills/angular-signals) | Reactive state with `signal()`, `computed()`, `effect()`, and RxJS interop |
| [angular-ssr](skills/angular-ssr) | Server-side rendering, hydration with `provideClientHydration()`, prerendering, and browser-only code patterns |
| [angular-testing](skills/angular-testing) | Testing with TestBed, component harnesses, signal testing, and HttpClient testing tools |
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

These skills target **Angular v17** with modern, compatible defaults:

- Explicit standalone declarations (`standalone: true`)
- Signal-based inputs, outputs, and queries
- Native control flow (`@if`, `@for`, `@switch`)
- `inject()` function for dependency injection
- Functional guards and interceptors
- RxJS interop with `toSignal()` and `toObservable()`
- Reactive Forms for stable production forms
- SSR hydration with `provideClientHydration()`

## Key Patterns

### Components

```typescript
@Component({
  standalone: true,
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ name() }}</h2>
    @if (showEmail()) {
      <p>{{ email() }}</p>
    }
  `,
})
export class UserCardComponent {
  name = input.required<string>();
  email = input<string>('');
  showEmail = input(false);
  selected = output<string>();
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

### HTTP + Signals Interop

```typescript
private userId = signal('123');
private user$ = toObservable(this.userId).pipe(
  switchMap(id => this.http.get<User>(`/api/users/${id}`))
);
user = toSignal(this.user$, { initialValue: null });
```

### Reactive Forms

```typescript
form = this.fb.nonNullable.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', [Validators.required, Validators.minLength(8)]],
});
```

## Contributing

Contributions are welcome! Please ensure any additions:

1. Target Angular v17 patterns
2. Follow the existing skill structure
3. Include practical, working code examples
4. Avoid deprecated patterns (NgModules for new standalone examples, `@Input()` decorators, `*ngIf`, etc.)

## Resources

- [Angular Documentation](https://angular.dev)
- [Angular AI Documentation](https://angular.dev/ai)
- [Skills.sh](https://skills.sh)

## License

MIT
