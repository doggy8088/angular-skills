---
name: angular-http
description: Implement HTTP data fetching in Angular 15 using HttpClient and RxJS. Use for API calls, loading states, request/response handling, retries, and interceptors. Triggers on API integration, data fetching, and Observable composition in Angular 15 apps.
---

# Angular HTTP & Data Fetching (v15)

Use `HttpClient` and RxJS for data fetching in Angular 15.

## Setup

```typescript
import { HttpClientModule } from '@angular/common/http';

@NgModule({
  imports: [BrowserModule, HttpClientModule],
})
export class AppModule {}
```

For standalone bootstrap:

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { provideHttpClient } from '@angular/common/http';

bootstrapApplication(AppComponent, {
  providers: [provideHttpClient()],
});
```

## Typed API Service

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface User {
  id: number;
  name: string;
  email: string;
}

@Injectable({ providedIn: 'root' })
export class UsersApi {
  private http = inject(HttpClient);
  private baseUrl = '/api/users';

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.baseUrl);
  }

  getUser(id: number): Observable<User> {
    return this.http.get<User>(`${this.baseUrl}/${id}`);
  }

  createUser(payload: Omit<User, 'id'>): Observable<User> {
    return this.http.post<User>(this.baseUrl, payload);
  }

  updateUser(id: number, payload: Partial<User>): Observable<User> {
    return this.http.patch<User>(`${this.baseUrl}/${id}`, payload);
  }

  deleteUser(id: number): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/${id}`);
  }
}
```

## Component Data Loading Pattern

```typescript
import { Component } from '@angular/core';
import { HttpErrorResponse } from '@angular/common/http';
import { Observable, of } from 'rxjs';
import { catchError } from 'rxjs/operators';

@Component({
  selector: 'app-users',
  template: `
    <ng-container *ngIf="users$ | async as users; else loadingTpl">
      <ul>
        <li *ngFor="let user of users">
          {{ user.name }} ({{ user.email }})
        </li>
      </ul>
    </ng-container>

    <ng-template #loadingTpl>Loading users...</ng-template>
    <p *ngIf="errorMessage">{{ errorMessage }}</p>
  `,
})
export class UsersComponent {
  users$: Observable<User[]> = this.api.getUsers().pipe(
    catchError((error: HttpErrorResponse) => {
      this.errorMessage = error.error?.message ?? 'Failed to load users';
      return of([]);
    })
  );
  errorMessage = '';

  constructor(private api: UsersApi) {}
}
```

## Common RxJS HTTP Patterns

```typescript
import { HttpErrorResponse } from '@angular/common/http';
import {
  catchError,
  debounceTime,
  distinctUntilChanged,
  filter,
  retry,
  switchMap,
  throwError,
} from 'rxjs';
import { FormControl } from '@angular/forms';

searchControl = new FormControl('', { nonNullable: true });

searchResults$ = this.searchControl.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  filter((q) => q.length >= 2),
  switchMap((q) => this.http.get<User[]>('/api/users', { params: { q } }))
);

getUser(id: number) {
  return this.http.get<User>(`/api/users/${id}`).pipe(
    retry(2),
    catchError((error: HttpErrorResponse) => {
      const message = error.error?.message ?? `Request failed (${error.status})`;
      return throwError(() => new Error(message));
    })
  );
}
```

## Loading and Error State with Subjects

```typescript
import { BehaviorSubject, EMPTY, finalize } from 'rxjs';

loading$ = new BehaviorSubject(false);
error$ = new BehaviorSubject<string | null>(null);
users$ = new BehaviorSubject<User[]>([]);

loadUsers() {
  this.loading$.next(true);
  this.error$.next(null);

  this.api
    .getUsers()
    .pipe(
      finalize(() => this.loading$.next(false)),
      catchError((err: Error) => {
        this.error$.next(err.message);
        return EMPTY;
      })
    )
    .subscribe((users) => this.users$.next(users));
}
```

```html
<p *ngIf="loading$ | async">Loading...</p>
<p *ngIf="error$ | async as error">{{ error }}</p>

<ul *ngIf="users$ | async as users">
  <li *ngFor="let user of users">{{ user.name }}</li>
</ul>
```

## Interceptors (Class-based)

```typescript
import {
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest,
  HTTP_INTERCEPTORS,
} from '@angular/common/http';
import { Injectable, NgModule } from '@angular/core';
import { Observable } from 'rxjs';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(
    req: HttpRequest<unknown>,
    next: HttpHandler
  ): Observable<HttpEvent<unknown>> {
    const token = localStorage.getItem('token');
    if (!token) return next.handle(req);

    const authReq = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` },
    });
    return next.handle(authReq);
  }
}

@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
  ],
})
export class CoreHttpModule {}
```

## Request Options

```typescript
this.http.get<User[]>('/api/users', {
  params: { page: '1', limit: '20', sort: 'name' },
  headers: { Authorization: 'Bearer token' },
  observe: 'response',
});
```

For advanced patterns, see [references/http-patterns.md](references/http-patterns.md).
