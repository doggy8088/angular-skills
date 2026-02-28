---
name: angular-http
description: Implement HTTP data access in Angular 12 using HttpClientModule, HttpClient, RxJS Observables, and class-based interceptors. Use for API integration, loading and error states, request options, and centralized auth/error handling.
---

# Angular HTTP (Angular 12)

Use `HttpClient` from `@angular/common/http` with Observable-based flows.

## Basic Setup

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule } from '@angular/common/http';

import { AppComponent } from './app.component';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, HttpClientModule],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

## Data Service Pattern

```typescript
// users.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface User {
  id: number;
  name: string;
  email: string;
}

@Injectable({ providedIn: 'root' })
export class UsersService {
  constructor(private http: HttpClient) {}

  list(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }

  getById(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }

  create(payload: Partial<User>): Observable<User> {
    return this.http.post<User>('/api/users', payload);
  }

  update(id: string, payload: Partial<User>): Observable<User> {
    return this.http.put<User>(`/api/users/${id}`, payload);
  }

  remove(id: string): Observable<void> {
    return this.http.delete<void>(`/api/users/${id}`);
  }
}
```

## Component Usage

```typescript
import { Component, OnInit } from '@angular/core';
import { UsersService, User } from './users.service';

@Component({
  selector: 'app-users',
  template: `
    <p *ngIf="loading">Loading...</p>
    <p *ngIf="error">{{ error }}</p>

    <ul *ngIf="!loading && !error">
      <li *ngFor="let user of users">{{ user.name }} ({{ user.email }})</li>
    </ul>
  `,
})
export class UsersComponent implements OnInit {
  users: User[] = [];
  loading = false;
  error = '';

  constructor(private usersService: UsersService) {}

  ngOnInit(): void {
    this.loading = true;
    this.usersService.list().subscribe({
      next: (users) => {
        this.users = users;
        this.loading = false;
      },
      error: () => {
        this.loading = false;
        this.error = 'Could not load users.';
      },
    });
  }
}
```

## Request Options

```typescript
this.http.get<User[]>('/api/users', {
  headers: {
    Authorization: `Bearer ${token}`,
    'Content-Type': 'application/json',
  },
  params: {
    page: '1',
    limit: '20',
    sort: 'name',
  },
  observe: 'response',
});
```

## Error Handling and Retry

```typescript
import { HttpErrorResponse } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError, retry } from 'rxjs/operators';

getUser(id: string): Observable<User> {
  return this.http.get<User>(`/api/users/${id}`).pipe(
    retry(2),
    catchError((error: HttpErrorResponse) => {
      if (error.status === 404) {
        return throwError(new Error('User not found'));
      }
      return throwError(new Error('Request failed'));
    })
  );
}
```

## Class-based Interceptors

### Auth Interceptor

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

  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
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

### Error Interceptor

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
  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 401) {
          // e.g. redirect to login
        }
        return throwError(error);
      })
    );
  }
}
```

### Register Interceptors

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

For Angular 12 details, see [HTTP Client](https://v12.angular.io/guide/http).

