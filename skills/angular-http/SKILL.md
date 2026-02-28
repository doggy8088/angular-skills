---
name: angular-http
description: Implement HTTP data fetching in Angular 11 using HttpClientModule, HttpClient, RxJS, and class-based HttpInterceptor implementations. Use for API calls, request/response handling, loading states, and error handling in NgModule-based apps.
---

# Angular HTTP & Data Fetching (Angular 11)

Use Angular 11 HTTP patterns: `HttpClientModule`, `HttpClient`, RxJS operators, and class-based interceptors.

## Module Setup

```typescript
// app.module.ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { HttpClientModule } from '@angular/common/http';

@NgModule({
  imports: [BrowserModule, HttpClientModule],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

## Service Pattern with HttpClient

```typescript
// user.service.ts
import { Injectable } from '@angular/core';
import { HttpClient, HttpErrorResponse, HttpParams } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError, retry } from 'rxjs/operators';

export interface User {
  id: string;
  name: string;
  email: string;
}

@Injectable({ providedIn: 'root' })
export class UserService {
  private readonly baseUrl = '/api/users';

  constructor(private http: HttpClient) {}

  getUsers(page = 1): Observable<User[]> {
    const params = new HttpParams().set('page', String(page));
    return this.http.get<User[]>(this.baseUrl, { params }).pipe(
      retry(1),
      catchError(this.handleError)
    );
  }

  getUser(id: string): Observable<User> {
    return this.http.get<User>(`${this.baseUrl}/${id}`).pipe(
      catchError(this.handleError)
    );
  }

  createUser(payload: Partial<User>): Observable<User> {
    return this.http.post<User>(this.baseUrl, payload).pipe(
      catchError(this.handleError)
    );
  }

  updateUser(id: string, payload: Partial<User>): Observable<User> {
    return this.http.put<User>(`${this.baseUrl}/${id}`, payload).pipe(
      catchError(this.handleError)
    );
  }

  deleteUser(id: string): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/${id}`).pipe(
      catchError(this.handleError)
    );
  }

  private handleError(error: HttpErrorResponse) {
    return throwError(error);
  }
}
```

## Component Patterns

### Observable + async pipe

```typescript
import { Component, OnInit } from '@angular/core';
import { Observable } from 'rxjs';
import { User, UserService } from './user.service';

@Component({
  selector: 'app-users',
  template: `
    <ng-container *ngIf="users$ | async as users; else loading">
      <ul>
        <li *ngFor="let user of users">{{ user.name }}</li>
      </ul>
    </ng-container>
    <ng-template #loading>Loading...</ng-template>
  `,
})
export class UsersComponent implements OnInit {
  users$: Observable<User[]>;

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.users$ = this.userService.getUsers();
  }
}
```

### Explicit loading + error state

```typescript
import { Component, OnInit } from '@angular/core';
import { User, UserService } from './user.service';

@Component({
  template: `
    <p *ngIf="loading">Loading...</p>
    <p *ngIf="errorMessage">{{ errorMessage }}</p>

    <ul *ngIf="!loading && !errorMessage">
      <li *ngFor="let user of users">{{ user.name }}</li>
    </ul>
  `,
})
export class UserListComponent implements OnInit {
  users: User[] = [];
  loading = false;
  errorMessage = '';

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.loading = true;
    this.userService.getUsers().subscribe(
      (users) => {
        this.users = users;
        this.loading = false;
      },
      () => {
        this.errorMessage = 'Failed to load users';
        this.loading = false;
      }
    );
  }
}
```

## Class-Based Interceptors (Angular 11)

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

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private authService: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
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
// app.module.ts
import { HTTP_INTERCEPTORS } from '@angular/common/http';

@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true },
  ],
})
export class AppModule {}
```

## Angular 11 Guardrails

- Prefer `HttpClientModule` and constructor injection.
- Use RxJS operators (`map`, `switchMap`, `catchError`, `retry`) for request composition.
- Use class-based `HttpInterceptor` with `HTTP_INTERCEPTORS`.
- Do **not** use `resource()`, `httpResource()`, `provideHttpClient()`, or `HttpInterceptorFn` in Angular 11 code.
