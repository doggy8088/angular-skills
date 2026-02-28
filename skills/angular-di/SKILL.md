---
name: angular-di
description: Implement dependency injection in Angular 16+ using inject(), injection tokens, and provider configuration. Use for service architecture, provider scopes, injectable tokens, and singleton vs scoped dependency management.
---

# Angular Dependency Injection

Configure and use dependency injection in Angular 16+ with `inject()` and providers.

## Basic Injection

### Using inject()

Use `inject()` in components, services, and functional APIs:

```typescript
import { Component, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { UserService } from './user.service';

@Component({
  selector: 'app-user-list',
  standalone: true,
  template: `...`,
})
export class UserListComponent {
  private http = inject(HttpClient);
  private userService = inject(UserService);

  users$ = this.userService.users$;

  refresh(): void {
    this.userService.loadUsers().subscribe();
  }
}
```

### Injectable Services

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { BehaviorSubject, tap } from 'rxjs';

export interface User {
  id: string;
  name: string;
}

@Injectable({
  providedIn: 'root',
})
export class UserService {
  private http = inject(HttpClient);

  private usersSubject = new BehaviorSubject<User[]>([]);
  readonly users$ = this.usersSubject.asObservable();

  loadUsers() {
    return this.http.get<User[]>('/api/users').pipe(
      tap(users => this.usersSubject.next(users))
    );
  }
}
```

## Provider Scopes

### Root Level (Singleton)

```typescript
@Injectable({
  providedIn: 'root',
})
export class AuthService {}

// Alternative: app.config.ts
import { ApplicationConfig } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [AuthService],
};
```

### Component Level (Instance per Component)

```typescript
@Component({
  selector: 'app-editor',
  standalone: true,
  providers: [EditorStateService],
  template: `...`,
})
export class EditorComponent {
  private editorState = inject(EditorStateService);
}
```

### Route Level

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: 'admin',
    providers: [AdminService],
    children: [
      { path: '', component: AdminDashboardComponent },
      { path: 'users', component: AdminUsersComponent },
    ],
  },
];
```

## Injection Tokens

### Creating Tokens

```typescript
import { InjectionToken } from '@angular/core';

export const API_URL = new InjectionToken<string>('API_URL');

export interface AppConfig {
  apiUrl: string;
  features: {
    darkMode: boolean;
    analytics: boolean;
  };
}

export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');

export const WINDOW = new InjectionToken<Window>('Window', {
  providedIn: 'root',
  factory: () => window,
});

export const LOCAL_STORAGE = new InjectionToken<Storage>('LocalStorage', {
  providedIn: 'root',
  factory: () => localStorage,
});
```

### Providing Token Values

```typescript
import { ApplicationConfig } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [
    { provide: API_URL, useValue: 'https://api.example.com' },
    {
      provide: APP_CONFIG,
      useValue: {
        apiUrl: 'https://api.example.com',
        features: { darkMode: true, analytics: true },
      },
    },
  ],
};
```

### Injecting Tokens

```typescript
import { Injectable, inject } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ApiService {
  private apiUrl = inject(API_URL);
  private config = inject(APP_CONFIG);
  private browserWindow = inject(WINDOW);

  getBaseUrl(): string {
    return this.apiUrl;
  }
}
```

## Provider Types

### useClass

```typescript
{ provide: Logger, useClass: ConsoleLogger }

{
  provide: Logger,
  useClass: environment.production
    ? ProductionLogger
    : ConsoleLogger,
}
```

### useValue

```typescript
{ provide: API_URL, useValue: 'https://api.example.com' }
{ provide: APP_CONFIG, useValue: { theme: 'dark', language: 'en' } }
```

### useFactory

```typescript
{
  provide: UserService,
  useFactory: (http: HttpClient, config: AppConfig) => {
    return new UserService(http, config.apiUrl);
  },
  deps: [HttpClient, APP_CONFIG],
}
```

### useExisting

```typescript
{ provide: AbstractLogger, useExisting: ConsoleLogger }

providers: [
  ConsoleLogger,
  { provide: Logger, useExisting: ConsoleLogger },
  { provide: ErrorLogger, useExisting: ConsoleLogger },
]
```

## Injection Options

### Optional Injection

```typescript
@Component({ standalone: true, template: `...` })
export class AnalyticsAwareComponent {
  private analytics = inject(AnalyticsService, { optional: true });

  trackEvent(name: string): void {
    this.analytics?.track(name);
  }
}
```

### Self, SkipSelf, Host

```typescript
@Component({
  standalone: true,
  providers: [LocalService],
  template: `...`,
})
export class ParentComponent {
  private local = inject(LocalService, { self: true });
}

@Component({ standalone: true, template: `...` })
export class ChildComponent {
  private parentService = inject(ParentService, { skipSelf: true });
  private hostService = inject(HostService, { host: true });
}
```

## Multi Providers

Collect multiple values under one token:

```typescript
import { InjectionToken } from '@angular/core';

export interface Validator {
  validate(value: string): string | null;
}

export const VALIDATORS = new InjectionToken<Validator[]>('VALIDATORS');

providers: [
  { provide: VALIDATORS, useClass: RequiredValidator, multi: true },
  { provide: VALIDATORS, useClass: EmailValidator, multi: true },
  { provide: VALIDATORS, useClass: MinLengthValidator, multi: true },
]

@Injectable({ providedIn: 'root' })
export class ValidationService {
  private validators = inject(VALIDATORS);

  validate(value: string): string[] {
    return this.validators
      .map(v => v.validate(value))
      .filter((error): error is string => !!error);
  }
}
```

### HTTP Interceptors

```typescript
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([
        authInterceptor,
        loggingInterceptor,
        errorInterceptor,
      ])
    ),
  ],
};
```

## App Initializers (Angular 16)

Run async code before bootstrapping with `APP_INITIALIZER`:

```typescript
import { APP_INITIALIZER, ApplicationConfig } from '@angular/core';

function initializeConfig(configService: ConfigService) {
  return () => configService.loadConfig();
}

function initializeSession(authService: AuthService) {
  return () => authService.checkSession();
}

export const appConfig: ApplicationConfig = {
  providers: [
    ConfigService,
    AuthService,
    {
      provide: APP_INITIALIZER,
      useFactory: initializeConfig,
      deps: [ConfigService],
      multi: true,
    },
    {
      provide: APP_INITIALIZER,
      useFactory: initializeSession,
      deps: [AuthService],
      multi: true,
    },
  ],
};
```

## Environment Injector

Create child injectors programmatically:

```typescript
import {
  EnvironmentInjector,
  Injectable,
  Provider,
  createEnvironmentInjector,
  inject,
} from '@angular/core';

@Injectable({ providedIn: 'root' })
export class PluginLoaderService {
  private parentInjector = inject(EnvironmentInjector);

  loadPlugin(providers: Provider[]): EnvironmentInjector {
    return createEnvironmentInjector(providers, this.parentInjector);
  }
}
```

## runInInjectionContext

```typescript
import {
  EnvironmentInjector,
  Injectable,
  inject,
  runInInjectionContext,
} from '@angular/core';

@Injectable({ providedIn: 'root' })
export class UtilityService {
  private injector = inject(EnvironmentInjector);

  executeWithDI<T>(fn: () => T): T {
    return runInInjectionContext(this.injector, fn);
  }
}
```

For advanced patterns, see [references/di-patterns.md](references/di-patterns.md).
