---
name: angular-http
description: Implement HTTP data fetching in Angular 13 applications using HttpClientModule, typed HttpClient services, RxJS operators, and class-based interceptors. Use for API calls, loading/error handling, and request/response pipelines in NgModule-based apps.
---

# Angular HTTP & Data Fetching (Angular 13)

Use Angular 13 HttpClient with NgModules, class-based interceptors, and RxJS pipelines.

## Angular 13 Scope

Use this skill when the project is Angular 13 and follows NgModule-era setup.

**Preferred Angular 13 patterns**
- Import `HttpClientModule` in `AppModule`
- Keep HTTP logic in injectable services with typed methods (`Observable<T>`)
- Use RxJS operators (`map`, `switchMap`, `retry`, `catchError`, `finalize`)
- Register interceptors with `HTTP_INTERCEPTORS`
- Use `*ngIf` and `*ngFor` in templates for loading/data states

**Do not use in this skill**
- `provideHttpClient()`
- `withInterceptors()`
- `HttpInterceptorFn`
- `httpResource()` or `resource()`
- signal-based control flow like `@if`/`@for` or `signal()`-driven HTTP state

## NgModule Setup (`HttpClientModule`)

```typescript
// app.module.ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { HttpClientModule, HTTP_INTERCEPTORS } from '@angular/common/http';

import { AppComponent } from './app.component';
import { AuthInterceptor } from './core/interceptors/auth.interceptor';

@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,
    HttpClientModule,
  ],
  providers: [
    {
      provide: HTTP_INTERCEPTORS,
      useClass: AuthInterceptor,
      multi: true,
    },
  ],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

## Typed `HttpClient` Service + RxJS Operators

```typescript
// users.service.ts
import { Injectable } from '@angular/core';
import { HttpClient, HttpErrorResponse, HttpParams } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError, map, retry } from 'rxjs/operators';

export interface User {
  id: number;
  name: string;
  email: string;
  roles: string[];
}

@Injectable({ providedIn: 'root' })
export class UsersService {
  private readonly apiUrl = '/api/users';

  constructor(private http: HttpClient) {}

  getUsers(page = 1): Observable<User[]> {
    const params = new HttpParams().set('page', String(page));

    return this.http.get<User[]>(this.apiUrl, { params }).pipe(
      retry(2),
      map((users) => users.filter((user) => !!user.email)),
      catchError(this.handleError)
    );
  }

  getUser(id: number): Observable<User> {
    return this.http.get<User>(`${this.apiUrl}/${id}`).pipe(
      catchError(this.handleError)
    );
  }

  private handleError(error: HttpErrorResponse) {
    const message = error.error?.message || `Request failed (${error.status})`;
    return throwError(() => new Error(message));
  }
}
```

## Component Pattern with `*ngIf` and `*ngFor`

```typescript
// user-list.component.ts
import { Component, OnInit } from '@angular/core';
import { finalize } from 'rxjs/operators';
import { User, UsersService } from './users.service';

@Component({
  selector: 'app-user-list',
  template: `
    <p *ngIf="isLoading">Loading users...</p>
    <p *ngIf="errorMessage">{{ errorMessage }}</p>

    <ul *ngIf="!isLoading && !errorMessage">
      <li *ngFor="let user of users">
        {{ user.name }} ({{ user.email }})
      </li>
    </ul>
  `,
})
export class UserListComponent implements OnInit {
  users: User[] = [];
  isLoading = false;
  errorMessage = '';

  constructor(private usersService: UsersService) {}

  ngOnInit(): void {
    this.loadUsers();
  }

  loadUsers(): void {
    this.isLoading = true;
    this.errorMessage = '';

    this.usersService.getUsers().pipe(
      finalize(() => (this.isLoading = false))
    ).subscribe({
      next: (users) => (this.users = users),
      error: (error: Error) => (this.errorMessage = error.message),
    });
  }
}
```

## Class-Based Interceptors (`HTTP_INTERCEPTORS`)

```typescript
// auth.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest,
} from '@angular/common/http';
import { Observable } from 'rxjs';
import { AuthService } from '../auth.service';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private authService: AuthService) {}

  intercept(
    req: HttpRequest<unknown>,
    next: HttpHandler
  ): Observable<HttpEvent<unknown>> {
    const token = this.authService.getToken();

    if (!token) {
      return next.handle(req);
    }

    const authReq = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` },
    });

    return next.handle(authReq);
  }
}
```

```typescript
// error.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpErrorResponse,
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest,
} from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError } from 'rxjs/operators';

@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  intercept(
    req: HttpRequest<unknown>,
    next: HttpHandler
  ): Observable<HttpEvent<unknown>> {
    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 401) {
          // Redirect to login or clear auth state here
        }
        return throwError(() => error);
      })
    );
  }
}
```

Register multiple interceptors in `AppModule`:

```typescript
providers: [
  { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
  { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true },
]
```

For advanced patterns, see [references/http-patterns.md](references/http-patterns.md).
