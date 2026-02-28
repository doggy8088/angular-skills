# Angular Skills

A collection of skills for AI-assisted Angular development. These skills provide coding agents such as Claude, Gemini, OpenCode, etc with Angular 15-compatible patterns, best practices, and code examples.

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
| [angular-component](skills/angular-component) | Components with `@Input()`/`@Output()`, OnPush change detection, host bindings, content projection, and lifecycle hooks |
| [angular-di](skills/angular-di) | Dependency injection with constructor injection, `inject()`, tokens, and provider configuration |
| [angular-directives](skills/angular-directives) | Attribute directives, structural directives, and host directive composition |
| [angular-forms](skills/angular-forms) | Template-driven and reactive forms with validation and form state patterns |
| [angular-http](skills/angular-http) | Data fetching with `HttpClient`, interceptors, and API service patterns |
| [angular-routing](skills/angular-routing) | Routing with lazy loading plus class-based or functional guards/resolvers |
| [angular-signals](skills/angular-signals) | State management guidance and migration notes for projects adopting newer Angular APIs |
| [angular-ssr](skills/angular-ssr) | Server-side rendering with Angular Universal, prerendering, and browser-only code patterns |
| [angular-testing](skills/angular-testing) | Testing with Jasmine, Karma, TestBed, and common Angular testing patterns |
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

These skills target **Angular 15 compatibility** with CLI-era defaults:

- NgModule-based architecture with optional standalone components
- `@Input()` / `@Output()` with `EventEmitter`
- Structural directives (`*ngIf`, `*ngFor`, `*ngSwitch`)
- Constructor injection and `inject()` where appropriate
- `HttpClient` and RxJS-based state management
- Template-driven and reactive forms

## Key Patterns

### Components

```typescript
@Component({
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h2>{{ name }}</h2>
    <p *ngIf="showEmail">{{ email }}</p>
  `,
})
export class UserCardComponent {
  @Input() name = '';
  @Input() email = '';
  @Input() showEmail = false;
  @Output() selected = new EventEmitter<string>();
}
```

### State (RxJS)

```typescript
private countSubject = new BehaviorSubject<number>(0);
count$ = this.countSubject.asObservable();

increment(): void {
  this.countSubject.next(this.countSubject.value + 1);
}
```

### Dependency Injection

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient, @Inject(APP_CONFIG) private config: AppConfig) {}
}
```

### HTTP

```typescript
getUser(id: string): Observable<User> {
  return this.http.get<User>(`/api/users/${id}`);
}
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

1. Target Angular 15-compatible patterns
2. Follow the existing skill structure
3. Include practical, working code examples
4. Avoid Angular 16+ only APIs unless clearly marked as optional migration guidance

## Resources

- [Angular Documentation](https://angular.dev)
- [Angular AI Documentation](https://angular.dev/ai)
- [Skills.sh](https://skills.sh)

## License

MIT
