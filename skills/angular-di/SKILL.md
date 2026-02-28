---
name: angular-di
description: Implement Angular 8 dependency injection using constructor injection, NgModule/Component providers, InjectionToken configuration, APP_INITIALIZER, and class-based HTTP interceptors.
---

# Angular Dependency Injection (Angular 8)

Use constructor injection by default, and configure providers in NgModules or components.

## Constructor Injection First

```typescript
import { Component, OnInit } from '@angular/core';
import { UserService } from './user.service';
import { AuditService } from './audit.service';

@Component({
  selector: 'app-user-list',
  template: `
    <ul>
      <li *ngFor="let user of users">{{ user.name }}</li>
    </ul>
  `
})
export class UserListComponent implements OnInit {
  users: Array<{ name: string }> = [];

  constructor(
    private userService: UserService,
    private auditService: AuditService
  ) {}

  ngOnInit(): void {
    this.auditService.track('user-list-opened');
    this.userService.getUsers().subscribe(users => (this.users = users));
  }
}
```

## Provider Registration

### NgModule-Level Providers (Application Singletons)

```typescript
import { NgModule } from '@angular/core';
import { HttpClientModule } from '@angular/common/http';
import { UserService } from './user.service';
import { AuditService } from './audit.service';

@NgModule({
  imports: [HttpClientModule],
  providers: [UserService, AuditService]
})
export class CoreModule {}
```

### Component-Level Providers (Scoped Instances)

```typescript
import { Component } from '@angular/core';
import { EditorStateService } from './editor-state.service';

@Component({
  selector: 'app-editor',
  template: `<p>Editor</p>`,
  providers: [EditorStateService]
})
export class EditorComponent {
  constructor(private editorState: EditorStateService) {}
}
```

## InjectionToken Patterns

```typescript
import { InjectionToken } from '@angular/core';

export interface AppConfig {
  apiUrl: string;
  retryCount: number;
}

export const APP_CONFIG = new InjectionToken<AppConfig>('app.config');
export const FEATURE_FLAG = new InjectionToken<boolean>('feature.flag');
```

```typescript
import { NgModule, Inject, Injectable } from '@angular/core';

@Injectable()
export class ApiService {
  constructor(@Inject(APP_CONFIG) private config: AppConfig) {}

  getBaseUrl(): string {
    return this.config.apiUrl;
  }
}

@NgModule({
  providers: [
    {
      provide: APP_CONFIG,
      useValue: {
        apiUrl: 'https://api.example.com',
        retryCount: 3
      }
    },
    { provide: FEATURE_FLAG, useValue: true },
    ApiService
  ]
})
export class AppConfigModule {}
```

## Provider Strategies

```typescript
providers: [
  { provide: LoggerService, useClass: ConsoleLoggerService },
  { provide: API_ENDPOINT, useValue: 'https://api.example.com' },
  {
    provide: ApiClient,
    useFactory: (http: HttpClient, cfg: AppConfig) => new ApiClient(http, cfg.apiUrl),
    deps: [HttpClient, APP_CONFIG]
  },
  { provide: ErrorHandlerService, useExisting: LoggerService }
]
```

## APP_INITIALIZER for Startup Work

```typescript
import { NgModule, APP_INITIALIZER } from '@angular/core';
import { ConfigService } from './config.service';

export function initializeConfig(configService: ConfigService): () => Promise<void> {
  return () => configService.load();
}

@NgModule({
  providers: [
    ConfigService,
    {
      provide: APP_INITIALIZER,
      useFactory: initializeConfig,
      deps: [ConfigService],
      multi: true
    }
  ]
})
export class AppInitModule {}
```

## HTTP Interceptors (Class-Based)

```typescript
import {
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest,
  HTTP_INTERCEPTORS
} from '@angular/common/http';
import { Injectable, NgModule } from '@angular/core';
import { Observable } from 'rxjs';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const authReq = req.clone({
      setHeaders: { Authorization: 'Bearer token' }
    });
    return next.handle(authReq);
  }
}

@Injectable()
export class LoggingInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    console.log('HTTP request:', req.url);
    return next.handle(req);
  }
}

@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: LoggingInterceptor, multi: true }
  ]
})
export class HttpInterceptorsModule {}
```

## Hierarchical Injection Modifiers

Use constructor parameter decorators for optional or scoped resolution.

```typescript
import { Component, Optional, Self, SkipSelf, Host } from '@angular/core';

@Component({
  selector: 'app-child',
  template: `<p>Child</p>`
})
export class ChildComponent {
  constructor(
    @Optional() private analytics: AnalyticsService,
    @Self() private localState: LocalStateService,
    @SkipSelf() private parentState: ParentStateService,
    @Host() private hostShell: ShellService
  ) {}
}
```

For deeper patterns, see [references/di-patterns.md](references/di-patterns.md).
