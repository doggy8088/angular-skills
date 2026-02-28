---
name: angular-di
description: Implement dependency injection in Angular 10 using constructor injection, InjectionToken, and NgModule/component providers.
---

# Angular Dependency Injection (Angular 10)

Use Angular 10 DI with constructor injection and provider configuration.

## Constructor Injection

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}
}

@Component({
  selector: 'app-users',
  template: `...`
})
export class UsersComponent {
  constructor(private userService: UserService) {}
}
```

## Injection Tokens

```typescript
export interface AppConfig {
  apiBaseUrl: string;
  enableAnalytics: boolean;
}

export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');

@NgModule({
  providers: [
    {
      provide: APP_CONFIG,
      useValue: {
        apiBaseUrl: '/api',
        enableAnalytics: true
      }
    }
  ]
})
export class AppModule {}
```

```typescript
@Injectable({ providedIn: 'root' })
export class ApiService {
  constructor(@Inject(APP_CONFIG) private config: AppConfig, private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(`${this.config.apiBaseUrl}/users`);
  }
}
```

## Provider Types

```typescript
@NgModule({
  providers: [
    { provide: Logger, useClass: ConsoleLogger },
    { provide: API_URL, useValue: '/api' },
    {
      provide: FeatureService,
      useFactory: (http: HttpClient, config: AppConfig) => new FeatureService(http, config.apiBaseUrl),
      deps: [HttpClient, APP_CONFIG]
    },
    { provide: OldLogger, useExisting: Logger }
  ]
})
export class CoreModule {}
```

## Component Scope Providers

```typescript
@Component({
  selector: 'app-editor',
  providers: [EditorStateService],
  template: `...`
})
export class EditorComponent {
  constructor(public state: EditorStateService) {}
}
```

## Multi Providers

```typescript
@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true }
  ]
})
export class AppModule {}
```

## App Initialization

```typescript
export function loadConfig(configService: ConfigService): () => Promise<void> {
  return () => configService.load();
}

@NgModule({
  providers: [
    ConfigService,
    {
      provide: APP_INITIALIZER,
      useFactory: loadConfig,
      deps: [ConfigService],
      multi: true
    }
  ]
})
export class AppModule {}
```
