# Angular Skills

A collection of skills for AI-assisted Angular 10 development. These skills guide coding agents toward Angular 10-compatible patterns, NgModule architecture, and RxJS-first state handling.

## Installation

Install all skills from this repository:

```bash
npx skills add analogjs/angular-skills
```

Or install individual skills:

```bash
npx skills add analogjs/angular-skills/skills/angular-component
npx skills add analogjs/angular-skills/skills/angular-forms
npx skills add analogjs/angular-skills/skills/angular-http
```

## Available Skills

| Skill | Description |
|-------|-------------|
| [angular-component](skills/angular-component) | NgModule-declared components with `@Input()` / `@Output()`, OnPush, and lifecycle hooks |
| [angular-di](skills/angular-di) | Constructor-based dependency injection, injection tokens, and provider scopes |
| [angular-directives](skills/angular-directives) | Attribute and structural directives with `Renderer2`, `HostBinding`, and `HostListener` |
| [angular-forms](skills/angular-forms) | Reactive Forms and template-driven forms using Angular 10 APIs |
| [angular-http](skills/angular-http) | HttpClient patterns with class-based interceptors and robust error handling |
| [angular-routing](skills/angular-routing) | `RouterModule.forRoot/forChild`, lazy-loaded feature modules, and class guards/resolvers |
| [angular-signals](skills/angular-signals) | Angular 10 reactive state patterns with RxJS `BehaviorSubject` and `Observable` |
| [angular-ssr](skills/angular-ssr) | Angular Universal (`@nguniversal/express-engine`) setup and SSR-safe code patterns |
| [angular-testing](skills/angular-testing) | Jasmine + Karma + TestBed testing patterns for Angular 10 |
| [angular-tooling](skills/angular-tooling) | Angular CLI v10 commands, generation, build, test, and workspace configuration |

## Angular Version

These skills target **Angular 10**:

- NgModule-based architecture (`AppModule`, feature modules, routing modules)
- `@Input()` / `@Output()` with `EventEmitter`
- Template control flow (`*ngIf`, `*ngFor`, `[ngSwitch]`)
- Constructor-based dependency injection
- Class-based guards, resolvers, and interceptors
- RxJS-based state management

## Key Patterns

### Component Inputs and Outputs

```typescript
@Component({
  selector: 'app-user-card',
  template: `
    <h2>{{ name }}</h2>
    <p *ngIf="showEmail">{{ email }}</p>
  `
})
export class UserCardComponent {
  @Input() name = '';
  @Input() email = '';
  @Input() showEmail = false;
  @Output() selected = new EventEmitter<string>();
}
```

### HTTP Service

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  getUser(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }
}
```

### Reactive Form

```typescript
this.loginForm = this.formBuilder.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', [Validators.required, Validators.minLength(8)]]
});
```

## Contributing

Contributions are welcome. Please ensure additions:

1. Target Angular 10-compatible patterns
2. Follow the existing skill structure
3. Include practical code examples
4. Avoid APIs introduced in much newer Angular versions unless clearly labeled

## Resources

- [Angular v10 Documentation](https://v10.angular.io/docs)
- [Angular v10 CLI Documentation](https://v10.angular.io/cli)
- [Skills.sh](https://skills.sh)

## License

MIT
