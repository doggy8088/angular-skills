---
name: angular-di
description: Implement dependency injection in Angular 13 using constructor injection, NgModule/component providers, injection tokens, and APP_INITIALIZER for startup async work. Use for service architecture and DI scope decisions in NgModule-based apps.
---

# Angular Dependency Injection (Angular 13)

Implement DI using Angular 13-safe, NgModule-first patterns.

## Angular 13 Scope

This guide targets **Angular 13.x** applications that bootstrap with `AppModule`.

### Do Not Use as Defaults (Angular 13)

- `provideAppInitializer` (use `APP_INITIALIZER`)
- `createEnvironmentInjector`
- `runInInjectionContext`
- Standalone `ApplicationConfig`-first provider setup as the primary pattern

## Basic Injection

### Constructor Injection (Baseline)

```typescript
import { Component } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { UserService } from './user.service';

@Component({
  selector: 'app-user-list',
  template: `...`,
})
export class UserListComponent {
  users$ = this.userService.getUsers();

  constructor(
    private readonly http: HttpClient,
    private readonly userService: UserService
  ) {}
}
```

### Injectable Services

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root',
})
export class UserService {
  constructor(private readonly http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
}
```

## Provider Scopes

### Root Scope (Singleton)

```typescript
@Injectable({
  providedIn: 'root',
})
export class AuthService {}
```

### NgModule Scope

```typescript
import { NgModule } from '@angular/core';

@NgModule({
  providers: [AdminAuditService],
})
export class AdminModule {}
```

Use NgModule providers when you want module-level wiring. In lazy-loaded modules, this creates a module injector scope for that lazy boundary.

### Component Scope (Instance per Component Tree)

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-editor',
  providers: [EditorStateService],
  template: `...`,
})
export class EditorComponent {
  constructor(private readonly editorState: EditorStateService) {}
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

### Providing Token Values (NgModule)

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
export class CoreModule {}
```

### Injecting Tokens via Constructor

```typescript
import { Inject, Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ApiService {
  constructor(
    @Inject(API_URL) private readonly apiUrl: string,
    @Inject(APP_CONFIG) private readonly config: AppConfig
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
```

### useValue

```typescript
{ provide: API_URL, useValue: 'https://api.example.com' }
```

### useFactory (with deps)

```typescript
{
  provide: UserService,
  useFactory: (http: HttpClient, config: AppConfig) =>
    new UserService(http, config.apiUrl),
  deps: [HttpClient, APP_CONFIG],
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

## APP_INITIALIZER (Async Bootstrap)

Run async work before Angular bootstraps by using the `APP_INITIALIZER` multi provider.

```typescript
import { APP_INITIALIZER, NgModule } from '@angular/core';

export function loadAppConfig(configService: ConfigService): () => Promise<void> {
  return () => configService.load();
}

@NgModule({
  providers: [
    ConfigService,
    {
      provide: APP_INITIALIZER,
      useFactory: loadAppConfig,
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
    useFactory: (config: ConfigService) => () => config.load(),
    deps: [ConfigService],
    multi: true,
  },
  {
    provide: APP_INITIALIZER,
    useFactory: (auth: AuthService) => () => auth.checkSession(),
    deps: [AuthService],
    multi: true,
  },
];
```

## `inject()` Guidance for Angular 13

Prefer constructor injection and `deps`-based provider factories in Angular 13 examples. Do not introduce `inject()`-first patterns for components and services.

For advanced patterns, see [references/di-patterns.md](references/di-patterns.md).
