# Angular Skills

A collection of skills for AI-assisted Angular development. These skills provide coding agents such as Claude, Gemini, OpenCode, etc with Angular 12-compatible patterns, best practices, and code examples.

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
| [angular-component](skills/angular-component) | NgModule-based components with `@Input()`/`@Output()`, OnPush change detection, host bindings, content projection, and lifecycle hooks |
| [angular-di](skills/angular-di) | Constructor-based dependency injection, injection tokens, provider configuration, and hierarchical DI patterns |
| [angular-directives](skills/angular-directives) | Attribute directives, structural directives, and reusable host interaction patterns |
| [angular-forms](skills/angular-forms) | Reactive Forms and template-driven forms with validation, field state management, and dynamic form patterns |
| [angular-http](skills/angular-http) | Data fetching with `HttpClient`, RxJS operators, interceptors, and robust error handling patterns |
| [angular-routing](skills/angular-routing) | Routing with lazy-loaded modules, class-based guards/resolvers, and route parameter handling |
| [angular-signals](skills/angular-signals) | Reactive state patterns centered on RxJS (`BehaviorSubject`, `Observable`) for Angular 12-compatible applications |
| [angular-ssr](skills/angular-ssr) | Server-side rendering with Angular Universal, prerendering, and browser-only code safeguards |
| [angular-testing](skills/angular-testing) | Testing with TestBed, Jasmine/Karma, HttpTestingController, and OnPush component patterns |
| [angular-tooling](skills/angular-tooling) | Angular CLI commands, code generation, build configuration, and workspace setup for Angular 12 |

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

These skills target **Angular 12.x** compatibility with established defaults:

- NgModule-based architecture and declarations
- Decorator-based inputs/outputs and view queries (`@Input()`, `@Output()`, `@ViewChild()`)
- Template control flow with `*ngIf`, `*ngFor`, and `*ngSwitch`
- Constructor-based dependency injection
- Class-based guards, resolvers, and interceptors
- Reactive Forms and template-driven forms

## Key Patterns

### Components

```typescript
@Component({
  selector: 'app-user-card',
  template: `
    <h2>{{ name }}</h2>
    <p *ngIf="showEmail">{{ email }}</p>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class UserCardComponent {
  @Input() name = '';
  @Input() email = '';
  @Input() showEmail = false;
  @Output() selected = new EventEmitter<string>();
}
```

### Reactive State (RxJS)

```typescript
const count$ = new BehaviorSubject(0);
const doubled$ = count$.pipe(map((count) => count * 2));

count$.subscribe((count) => {
  console.log('Count changed:', count);
});
```

### Dependency Injection

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(
    private http: HttpClient,
    @Inject(APP_CONFIG) private config: AppConfig
  ) {}
}
```

### HTTP

```typescript
user$ = this.http.get<User>(`/api/users/${this.userId}`);
```

### Reactive Forms

```typescript
loginForm = this.fb.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', Validators.required],
});
```

## Contributing

Contributions are welcome! Please ensure any additions:

1. Target Angular 12-compatible patterns
2. Follow the existing skill structure
3. Include practical, working code examples
4. Avoid APIs unavailable in Angular 12 unless clearly marked as migration guidance

## Resources

- [Angular 12 Documentation](https://v12.angular.io/docs)
- [Angular Update Guide](https://update.angular.io/)
- [Skills.sh](https://skills.sh)

## License

MIT
