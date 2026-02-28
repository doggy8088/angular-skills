---
name: angular-di
description: Implement dependency injection in Angular 12 using constructor injection, InjectionToken, NgModule providers, and class-based interceptors.
---

# Angular Dependency Injection

Configure and use dependency injection in Angular 12 with constructor injection and providers.

## Basic Injection

### Constructor Injection

```typescript
import { Component } from '@angular/core';
import { UserService } from './user.service';

@Component({
  selector: 'app-user-list',
  template: `...`,
})
export class UserListComponent {
  users$ = this.userService.getUsers();

  constructor(private userService: UserService) {}
}
```

### Injectable Services

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { BehaviorSubject, Observable } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable({
  providedIn: 'root',
})
export class UserService {
  private usersSubject = new BehaviorSubject<User[]>([]);
  readonly users$: Observable<User[]> = this.usersSubject.asObservable();

  constructor(private http: HttpClient) {}

  loadUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users').pipe(
      tap(users => this.usersSubject.next(users))
    );
  }

  getUsers(): Observable<User[]> {
    return this.users$;
  }
}
```

## Provider Scopes

### Root Level (Singleton)

```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {}
```

### Module Level (Feature Scope)

```typescript
import { NgModule } from '@angular/core';

@NgModule({
  providers: [AdminService],
})
export class AdminModule {}
```

### Component Level (Instance per Component)

```typescript
@Component({
  selector: 'app-editor',
  providers: [EditorStateService],
  template: `...`,
})
export class EditorComponent {
  constructor(private editorState: EditorStateService) {}
}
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
```

### Providing Token Values

```typescript
import { NgModule } from '@angular/core';

@NgModule({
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
})
export class AppModule {}
```

### Injecting Tokens

```typescript
import { Inject, Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ApiService {
  constructor(
    @Inject(API_URL) private apiUrl: string,
    @Inject(APP_CONFIG) private config: AppConfig
  ) {}

  getBaseUrl(): string {
    return this.apiUrl;
  }
}
```

## Provider Types

### useClass

```typescript
{ provide: LoggerService, useClass: ConsoleLoggerService }

{
  provide: LoggerService,
  useClass: environment.production ? ProductionLoggerService : ConsoleLoggerService,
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
  useFactory: (http: HttpClient, apiUrl: string) => new UserService(http, apiUrl),
  deps: [HttpClient, API_URL],
}
```

### useExisting

```typescript
providers: [
  ConsoleLoggerService,
  { provide: LoggerService, useExisting: ConsoleLoggerService },
  { provide: ErrorLoggerService, useExisting: ConsoleLoggerService },
]
```

## Injection Options

### Optional Injection

```typescript
import { Optional } from '@angular/core';

@Component({ template: `...` })
export class TrackingButtonComponent {
  constructor(@Optional() private analytics: AnalyticsService | null) {}

  trackEvent(name: string): void {
    this.analytics?.track(name);
  }
}
```

### Self, SkipSelf, Host

```typescript
import { Host, Self, SkipSelf } from '@angular/core';

@Component({
  selector: 'app-child',
  template: `...`,
})
export class ChildComponent {
  constructor(
    @Self() private localService: LocalService,
    @SkipSelf() private parentService: ParentService,
    @Host() private hostService: HostService
  ) {}
}
```

## Multi Providers

Collect multiple values for the same token.

```typescript
export const VALIDATORS = new InjectionToken<Validator[]>('VALIDATORS');

@NgModule({
  providers: [
    { provide: VALIDATORS, useClass: RequiredValidator, multi: true },
    { provide: VALIDATORS, useClass: EmailValidator, multi: true },
    { provide: VALIDATORS, useClass: MinLengthValidator, multi: true },
  ],
})
export class ValidationModule {}
```

### HTTP Interceptors (Multi Provider)

```typescript
import { HTTP_INTERCEPTORS, HttpEvent, HttpHandler, HttpInterceptor, HttpRequest } from '@angular/common/http';
import { Injectable, NgModule } from '@angular/core';
import { Observable } from 'rxjs';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = localStorage.getItem('token');

    if (!token) {
      return next.handle(req);
    }

    const cloned = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` },
    });

    return next.handle(cloned);
  }
}

@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
  ],
})
export class CoreModule {}
```

## App Initializers

Run async code before app startup with `APP_INITIALIZER`.

```typescript
import { APP_INITIALIZER, NgModule } from '@angular/core';

export function loadConfig(configService: ConfigService): () => Promise<void> {
  return () => configService.loadConfig();
}

@NgModule({
  providers: [
    ConfigService,
    {
      provide: APP_INITIALIZER,
      useFactory: loadConfig,
      deps: [ConfigService],
      multi: true,
    },
  ],
})
export class AppModule {}
```

### Multiple Initializers

```typescript
providers: [
  {
    provide: APP_INITIALIZER,
    useFactory: loadConfig,
    deps: [ConfigService],
    multi: true,
  },
  {
    provide: APP_INITIALIZER,
    useFactory: checkSession,
    deps: [AuthService],
    multi: true,
  },
]
```

## Injector Hierarchy

Angular 12 resolves dependencies from the closest injector first:
- Component injector (`@Component.providers`)
- Module injector (`@NgModule.providers`)
- Root injector (`providedIn: 'root'`)

Use narrower scopes only when you need isolated state.

## Manual Injector Access

```typescript
import { Injector } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class PluginLoaderService {
  constructor(private injector: Injector) {}

  getLogger(): LoggerService {
    return this.injector.get(LoggerService);
  }
}
```

For Angular 12 details, see [Dependency Injection](https://v12.angular.io/guide/architecture-services).

