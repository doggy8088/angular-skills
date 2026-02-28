# Angular Skills

A collection of skills for AI-assisted Angular development. These skills provide coding agents such as Claude, Gemini, OpenCode, etc with up-to-date Angular 19 patterns, best practices, and code examples.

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
| [angular-forms](skills/angular-forms) | Reactive Forms (typed APIs) and custom controls with `ControlValueAccessor`; Signal Forms are compatibility-only notes |
| [angular-http](skills/angular-http) | Data fetching with HttpClient + functional interceptors as baseline, plus optional experimental `httpResource()` / `resource()` |
| [angular-routing](skills/angular-routing) | Routing with lazy loading, functional guards/resolvers, and signal-based route parameters |
| [angular-signals](skills/angular-signals) | Reactive state with `signal()`, `computed()`, `linkedSignal()`, `effect()`, and RxJS interop |
| [angular-ssr](skills/angular-ssr) | Server-side rendering, incremental hydration, prerendering, and browser-only code patterns |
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

These skills target **Angular 19** with modern defaults:

- Standalone components (no `standalone: true` needed)
- Signal-based inputs, outputs, and queries
- Native control flow (`@if`, `@for`, `@switch`)
- `inject()` function for dependency injection
- Functional guards and interceptors
- Typed Reactive Forms as the baseline (`NonNullableFormBuilder`, `FormGroup`, `FormArray`)

## Key Patterns

### Components

```typescript
@Component({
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

### Dependency Injection

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private config = inject(APP_CONFIG);
}
```

### HTTP Resources (Experimental Opt-In)

Use `HttpClient` + interceptors as the Angular 19 baseline; only opt into `httpResource()` when you explicitly choose experimental APIs.

```typescript
userResource = httpResource<User>(() => `/api/users/${this.userId()}`);
```

### Reactive Forms (Baseline)

```typescript
private fb = inject(NonNullableFormBuilder);

readonly loginForm = this.fb.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', [Validators.required, Validators.minLength(8)]],
});
```

## Contributing

Contributions are welcome! Please ensure any additions:

1. Target Angular 19 patterns
2. Follow the existing skill structure
3. Include practical, working code examples
4. Avoid deprecated patterns (NgModules, `@Input()` decorators, `*ngIf`, etc.)

## Resources

- [Angular Documentation](https://angular.dev)
- [Angular AI Documentation](https://angular.dev/ai)
- [Skills.sh](https://skills.sh)

## License

MIT
