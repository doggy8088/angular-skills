---
name: angular-di
description: Implement dependency injection in Angular 9 using constructor injection, InjectionToken, and NgModule/component providers.
---

# Angular Dependency Injection (Angular 9)

Use Angular 9 DI with constructor injection and provider configuration in modules and components.

## Constructor Injection

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private readonly http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
}
```

## Provider Scopes

### Root Provider

```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {}
```

### NgModule Provider

```typescript
@NgModule({
  providers: [FeatureService]
})
export class FeatureModule {}
```

### Component Provider (Scoped Instance)

```typescript
@Component({
  selector: 'app-editor',
  template: '<p>Editor</p>',
  providers: [EditorStateService]
})
export class EditorComponent {
  constructor(public readonly state: EditorStateService) {}
}
```

## Injection Tokens

```typescript
import { InjectionToken, NgModule } from '@angular/core';

export interface AppConfig {
  apiUrl: string;
  production: boolean;
}

export const APP_CONFIG = new InjectionToken<AppConfig>('app.config');

@NgModule({
  providers: [
    {
      provide: APP_CONFIG,
      useValue: {
        apiUrl: 'https://api.example.com',
        production: false
      }
    }
  ]
})
export class CoreModule {}
```

```typescript
@Injectable({ providedIn: 'root' })
export class ApiService {
  constructor(@Inject(APP_CONFIG) private readonly config: AppConfig) {}

  get apiUrl(): string {
    return this.config.apiUrl;
  }
}
```

## APP_INITIALIZER

```typescript
import { APP_INITIALIZER, NgModule } from '@angular/core';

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

## Class-Based HTTP Interceptors

```typescript
import { HTTP_INTERCEPTORS, HttpEvent, HttpHandler, HttpInterceptor, HttpRequest } from '@angular/common/http';
import { Injectable, NgModule } from '@angular/core';
import { Observable } from 'rxjs';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    const cloned = req.clone({ setHeaders: { Authorization: 'Bearer token' } });
    return next.handle(cloned);
  }
}

@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }
  ]
})
export class CoreHttpModule {}
```

For advanced DI patterns, see [references/di-patterns.md](references/di-patterns.md).

