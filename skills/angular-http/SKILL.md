---
name: angular-http
description: Implement HTTP data fetching in Angular v17 using HttpClient, RxJS streams, toSignal(), and functional interceptors. Use for API calls, loading/error handling, retries, cancellation, and converting observable streams for signal-based templates.
---

# Angular HTTP & Data Fetching

Use **HttpClient** as the primary API abstraction in Angular 17. Use RxJS in services and convert streams to signals in components when needed.

## Setup HttpClient

```typescript
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

## Service Pattern

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

export interface User {
  id: string;
  name: string;
  email: string;
}

@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private baseUrl = '/api/users';

  getUsers() {
    return this.http.get<User[]>(this.baseUrl);
  }

  getUserById(id: string) {
    return this.http.get<User>(`${this.baseUrl}/${id}`);
  }

  updateUser(id: string, payload: Partial<User>) {
    return this.http.patch<User>(`${this.baseUrl}/${id}`, payload);
  }
}
```

## Convert HTTP Streams to Signals

```typescript
import { Component, computed, effect, inject, signal } from '@angular/core';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { catchError, of, switchMap } from 'rxjs';

@Component({
  standalone: true,
  selector: 'app-user-profile',
  template: `
    @if (loading()) {
      <p>Loading...</p>
    } @else if (error()) {
      <p>Error: {{ error() }}</p>
    } @else if (user()) {
      <h2>{{ user()!.name }}</h2>
      <p>{{ user()!.email }}</p>
    }
  `,
})
export class UserProfile {
  private userService = inject(UserService);

  userId = signal('1');
  loading = signal(true);
  error = signal<string | null>(null);

  private user$ = toObservable(this.userId).pipe(
    switchMap(id => {
      this.loading.set(true);
      this.error.set(null);
      return this.userService.getUserById(id).pipe(
        catchError(() => {
          this.error.set('Failed to load user');
          return of(null);
        })
      );
    })
  );

  user = toSignal(this.user$, { initialValue: null });
  hasUser = computed(() => !!this.user());

  constructor() {
    effect(() => {
      this.user();
      this.loading.set(false);
    });
  }
}
```

## Functional Interceptor

```typescript
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();

  if (!token) {
    return next(req);
  }

  const authReq = req.clone({
    setHeaders: { Authorization: `Bearer ${token}` },
  });

  return next(authReq);
};
```

## Guidance

- Keep request logic in services
- Use `switchMap` to cancel stale requests when inputs change
- Normalize API errors in one place (interceptor or service)
- Test with `HttpClientTestingModule` and `HttpTestingController`

See advanced examples in [references/http-patterns.md](references/http-patterns.md).
