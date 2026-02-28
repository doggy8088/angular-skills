---
name: angular-http
description: Implement HTTP data fetching in Angular 18 with HttpClient and provideHttpClient. Use for API calls, request/response handling, loading and error states, retry logic, and interceptors. Newer signal resource APIs are optional and documented separately.
---

# Angular HTTP & Data Fetching (Angular 18 Baseline)

Use **HttpClient** with `provideHttpClient()` as the primary/default HTTP approach in Angular 18.

## Basic Setup

```typescript
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [provideHttpClient()],
};
```

```typescript
// users.service.ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

export interface User {
  id: number;
  name: string;
  email: string;
}

@Injectable({ providedIn: 'root' })
export class UsersService {
  private http = inject(HttpClient);

  getUser(id: string) {
    return this.http.get<User>(`/api/users/${id}`);
  }

  getUsers() {
    return this.http.get<User[]>('/api/users');
  }
}
```

## HttpClient in Components

```typescript
import { Component, inject } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { UsersService } from './users.service';

@Component({
  selector: 'app-user-list',
  template: `
    @if (users().length === 0) {
      <p>No users loaded</p>
    } @else {
      <ul>
        @for (user of users(); track user.id) {
          <li>{{ user.name }} ({{ user.email }})</li>
        }
      </ul>
    }
  `,
})
export class UserList {
  private usersService = inject(UsersService);

  users = toSignal(this.usersService.getUsers(), { initialValue: [] });
}
```

## HTTP Methods

```typescript
private http = inject(HttpClient);

// GET
getUser(id: string) {
  return this.http.get<User>(`/api/users/${id}`);
}

// POST
createUser(user: CreateUserDto) {
  return this.http.post<User>('/api/users', user);
}

// PUT
updateUser(id: string, user: UpdateUserDto) {
  return this.http.put<User>(`/api/users/${id}`, user);
}

// PATCH
patchUser(id: string, changes: Partial<User>) {
  return this.http.patch<User>(`/api/users/${id}`, changes);
}

// DELETE
deleteUser(id: string) {
  return this.http.delete<void>(`/api/users/${id}`);
}
```

## Request Options

```typescript
this.http.get<User[]>('/api/users', {
  headers: {
    Authorization: `Bearer ${token}`,
    'X-Client-Version': 'web-1',
  },
  params: {
    page: '1',
    limit: '20',
    sort: 'name',
  },
  observe: 'response',
  responseType: 'json',
});
```

## Interceptors

### Functional Interceptor (Recommended)

```typescript
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { Router } from '@angular/router';
import { inject } from '@angular/core';
import { catchError, tap, throwError } from 'rxjs';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();
  if (!token) return next(req);

  return next(
    req.clone({
      setHeaders: { Authorization: `Bearer ${token}` },
    })
  );
};

export const errorInterceptor: HttpInterceptorFn = (req, next) =>
  next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status === 401) {
        inject(Router).navigate(['/login']);
      }
      return throwError(() => error);
    })
  );

export const loggingInterceptor: HttpInterceptorFn = (req, next) => {
  const started = Date.now();
  return next(req).pipe(
    tap({
      next: () => console.log(`${req.method} ${req.url} - ${Date.now() - started}ms`),
      error: (err) => console.error(`${req.method} ${req.url} failed`, err),
    })
  );
};
```

### Register Interceptors

```typescript
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor, errorInterceptor, loggingInterceptor])
    ),
  ],
};
```

## Error Handling

```typescript
import { HttpErrorResponse } from '@angular/common/http';
import { catchError, retry, throwError } from 'rxjs';

getUser(id: string) {
  return this.http.get<User>(`/api/users/${id}`).pipe(
    retry(2),
    catchError((error: HttpErrorResponse) => {
      console.error('Error fetching user:', error);
      const message = error.error?.message ?? 'Failed to load user';
      return throwError(() => new Error(message));
    })
  );
}
```

## Loading States Pattern

```typescript
import { Component, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { firstValueFrom } from 'rxjs';

@Component({
  selector: 'app-user-profile',
  template: `
    @if (isLoading()) {
      <p>Loading...</p>
    } @else if (error()) {
      <p>Error: {{ error() }}</p>
      <button (click)="loadUser()">Retry</button>
    } @else if (user()) {
      <h1>{{ user()!.name }}</h1>
      <p>{{ user()!.email }}</p>
    }
  `,
})
export class UserProfile {
  private http = inject(HttpClient);

  user = signal<User | null>(null);
  isLoading = signal(false);
  error = signal<string | null>(null);

  async loadUser() {
    this.isLoading.set(true);
    this.error.set(null);

    try {
      const result = await firstValueFrom(this.http.get<User>('/api/users/123'));
      this.user.set(result);
    } catch {
      this.error.set('Unable to load user');
    } finally {
      this.isLoading.set(false);
    }
  }
}
```

## Request Cancellation

```typescript
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { takeUntilDestroyed, toObservable, toSignal } from '@angular/core/rxjs-interop';
import { catchError, debounceTime, distinctUntilChanged, filter, of, switchMap } from 'rxjs';

@Component({...})
export class SearchUsers {
  private http = inject(HttpClient);
  private destroyRef = inject(DestroyRef);

  query = signal('');

  results = toSignal(
    toObservable(this.query).pipe(
      debounceTime(300),
      distinctUntilChanged(),
      filter((q) => q.length >= 2),
      switchMap((q) =>
        this.http.get<User[]>(`/api/search?q=${q}`).pipe(
          catchError(() => of([]))
        )
      ),
      takeUntilDestroyed(this.destroyRef)
    ),
    { initialValue: [] }
  );
}
```

## Testing HTTP

```typescript
import { TestBed } from '@angular/core/testing';
import {
  HttpTestingController,
  provideHttpClientTesting,
} from '@angular/common/http/testing';
import { provideHttpClient } from '@angular/common/http';

describe('UsersService', () => {
  let service: UsersService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [UsersService, provideHttpClient(), provideHttpClientTesting()],
    });

    service = TestBed.inject(UsersService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  it('creates a user', () => {
    const body = { name: 'Test', email: 'test@example.com' };

    service.createUser(body).subscribe((user) => {
      expect(user.name).toBe('Test');
    });

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('POST');
    req.flush({ id: 1, ...body });
  });

  afterEach(() => httpMock.verify());
});
```

For advanced HttpClient patterns, see [references/http-patterns.md](references/http-patterns.md).
