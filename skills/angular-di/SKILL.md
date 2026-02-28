---
name: angular-di
description: Implement dependency injection in Angular 11 using constructor injection, NgModule/component providers, injection tokens, and APP_INITIALIZER patterns. Use for service architecture, provider configuration, and singleton vs scoped services.
---

# Angular Dependency Injection (Angular 11)

Configure and use dependency injection in Angular 11 with constructor injection and providers.

## Angular 11 Compatibility

Prefer constructor injection and NgModule/component providers. Avoid `inject()`-centric patterns and `ApplicationConfig` provider setup from newer Angular versions.

## Basic Injection

### Constructor Injection (Recommended)

```typescript
import { Component, OnInit } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { UserService } from './user.service';

@Component({
  selector: 'app-user-list',
  template: `...`,
})
export class UserListComponent implements OnInit {
  users: User[] = [];

  constructor(
    private http: HttpClient,
    private userService: UserService
  ) {}

  ngOnInit(): void {
    this.userService.getUsers().subscribe(users => {
      this.users = users;
    });
  }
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
  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
}
```

## Provider Scopes

### Root Level (Singleton)

```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {}
```

```typescript
// app.module.ts (alternative)
import { NgModule } from '@angular/core';

@NgModule({
  providers: [AuthService],
})
export class AppModule {}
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
import { Component } from '@angular/core';

@Component({
  selector: 'app-editor',
  template: `...`,
  providers: [EditorStateService],
})
export class EditorComponent {
  constructor(private editorState: EditorStateService) {}
}
```

## Injection Tokens

### Creating Tokens

```typescript
import { InjectionToken } from '@angular/core';

export interface AppConfig {
  apiUrl: string;
  features: {
    darkMode: boolean;
    analytics: boolean;
  };
}

export const API_URL = new InjectionToken<string>('API_URL');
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

@Injectable()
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
```

### useValue

```typescript
{ provide: API_URL, useValue: 'https://api.example.com' }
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
providers: [
  ConsoleLoggerService,
  { provide: LoggerService, useExisting: ConsoleLoggerService },
  { provide: ErrorLoggerService, useExisting: ConsoleLoggerService },
]
```

## Injection Decorators

Use constructor parameter decorators for optional and scoped lookup rules.

```typescript
import { Host, Injectable, Optional, Self, SkipSelf } from '@angular/core';

@Injectable()
export class ChildService {
  constructor(
    @Optional() private analytics: AnalyticsService | null,
    @Self() private localService: LocalService,
    @SkipSelf() private parentService: ParentService,
    @Host() private hostService: HostService
  ) {}
}
```

## Multi Providers

```typescript
import { InjectionToken, NgModule } from '@angular/core';

export const VALIDATORS = new InjectionToken<Validator[]>('VALIDATORS');

@NgModule({
  providers: [
    { provide: VALIDATORS, useClass: RequiredValidator, multi: true },
    { provide: VALIDATORS, useClass: EmailValidator, multi: true },
    { provide: VALIDATORS, useClass: MinLengthValidator, multi: true },
  ],
})
export class SharedModule {}
```

### HTTP Interceptors (Class-Based)

```typescript
import {
  HTTP_INTERCEPTORS,
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest,
} from '@angular/common/http';
import { Injectable, NgModule } from '@angular/core';
import { Observable } from 'rxjs';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const authReq = req.clone({
      setHeaders: { Authorization: 'Bearer token' },
    });

    return next.handle(authReq);
  }
}

@NgModule({
  providers: [{ provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }],
})
export class CoreModule {}
```

## App Initialization (APP_INITIALIZER)

Run async setup before bootstrap with `APP_INITIALIZER`.

```typescript
import { APP_INITIALIZER, NgModule } from '@angular/core';

export function initConfig(configService: ConfigService) {
  return () => configService.loadConfig();
}

@NgModule({
  providers: [
    ConfigService,
    {
      provide: APP_INITIALIZER,
      useFactory: initConfig,
      deps: [ConfigService],
      multi: true,
    },
  ],
})
export class AppModule {}
```

### Multiple Initializers

```typescript
export function initAuth(authService: AuthService) {
  return () => authService.checkSession();
}

@NgModule({
  providers: [
    {
      provide: APP_INITIALIZER,
      useFactory: initConfig,
      deps: [ConfigService],
      multi: true,
    },
    {
      provide: APP_INITIALIZER,
      useFactory: initAuth,
      deps: [AuthService],
      multi: true,
    },
  ],
})
export class AppModule {}
```
