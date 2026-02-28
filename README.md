# Angular Skills

A collection of skills for AI-assisted Angular 9 development. These skills guide coding agents toward Angular 9 patterns, NgModule-based architecture, and RxJS-first state handling.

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

Give the GitHub repo a ⭐️!

## Available Skills

| Skill | Description |
|-------|-------------|
| [angular-component](skills/angular-component) | Components declared in NgModules with `@Input()`/`@Output()`, change detection, and lifecycle hooks |
| [angular-di](skills/angular-di) | Constructor-based dependency injection, injection tokens, and provider scoping |
| [angular-directives](skills/angular-directives) | Attribute/structural directives, host listeners, and reusable DOM behavior |
| [angular-forms](skills/angular-forms) | Reactive Forms and template-driven forms with Angular 9 validation patterns |
| [angular-http](skills/angular-http) | HttpClient requests, class-based interceptors, retries, and error handling |
| [angular-routing](skills/angular-routing) | RouterModule-based routing with lazy-loaded modules and class guards/resolvers |
| [angular-signals](skills/angular-signals) | RxJS state management with `BehaviorSubject`, `Observable`, and `async` pipe |
| [angular-ssr](skills/angular-ssr) | Angular Universal setup with `@nguniversal/express-engine` |
| [angular-testing](skills/angular-testing) | Jasmine/Karma/TestBed patterns for components, services, and HTTP |
| [angular-tooling](skills/angular-tooling) | Angular CLI v9 commands, code generation, and `angular.json` configuration |

## Angular Version

These skills target **Angular 9**:

- NgModule-based application structure
- `RouterModule.forRoot` / `forChild` routing
- Class-based guards, resolvers, and interceptors
- Reactive Forms with `FormGroup`, `FormControl`, and validators
- RxJS-first component and shared state patterns

## Key Patterns

### Components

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

### Reactive Form

```typescript
this.loginForm = this.formBuilder.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', [Validators.required, Validators.minLength(8)]]
});
```

### HTTP Data Fetching

```typescript
getUser(id: string): Observable<User> {
  return this.http.get<User>(`/api/users/${id}`);
}
```

## Contributing

Contributions are welcome. Please ensure any additions:

1. Target Angular 9 patterns
2. Follow the existing skill structure
3. Include practical, working code examples
4. Avoid APIs introduced in much newer Angular versions unless clearly labeled as migration notes

## Links

- [Angular Documentation](https://angular.io/docs)
- [Angular AI Documentation](https://angular.dev/ai)
- [Skills.sh](https://skills.sh)

## License

MIT
