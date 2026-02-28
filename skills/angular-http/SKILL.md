---
name: angular-http
description: Implement HTTP data access in Angular 8 with HttpClientModule, Observable pipelines, class-based interceptors, and robust API error handling.
---

# Angular HTTP (Angular 8 Compatible)

Use `HttpClient` + RxJS to call APIs in services and consume results in components.

## 1) Import `HttpClientModule` once at root

```typescript
// app.module.ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { HttpClientModule } from '@angular/common/http';

import { AppComponent } from './app.component';

@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,
    HttpClientModule
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

## 2) Recipe: typed service with `pipe`, `map`, `retry`, `catchError`

```typescript
// users.service.ts
import { Injectable } from '@angular/core';
import {
  HttpClient,
  HttpErrorResponse,
  HttpHeaders,
  HttpParams
} from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError, map, retry } from 'rxjs/operators';

export interface User {
  id: number;
  name: string;
  email: string;
}

@Injectable({ providedIn: 'root' })
export class UsersService {
  private readonly baseUrl = '/api/users';

  constructor(private http: HttpClient) {}

  listUsers(search: string, page: number): Observable<User[]> {
    const params = new HttpParams()
      .set('q', search || '')
      .set('page', String(page));

    const headers = new HttpHeaders()
      .set('X-Client', 'angular-web');

    return this.http.get<User[]>(this.baseUrl, { params: params, headers: headers }).pipe(
      map(function(users: User[]) { return users || []; }),
      retry(2),
      catchError(this.handleError)
    );
  }

  getUser(id: number): Observable<User> {
    return this.http.get<User>(this.baseUrl + '/' + id).pipe(
      catchError(this.handleError)
    );
  }

  createUser(payload: Partial<User>): Observable<User> {
    return this.http.post<User>(this.baseUrl, payload).pipe(
      catchError(this.handleError)
    );
  }

  updateUser(id: number, payload: Partial<User>): Observable<User> {
    return this.http.put<User>(this.baseUrl + '/' + id, payload).pipe(
      catchError(this.handleError)
    );
  }

  deleteUser(id: number): Observable<{}> {
    return this.http.delete(this.baseUrl + '/' + id).pipe(
      catchError(this.handleError)
    );
  }

  private handleError(error: HttpErrorResponse) {
    let message = 'An unexpected error occurred.';
    if (error.error instanceof ErrorEvent) {
      message = 'Network error: ' + error.error.message;
    } else if (error.status) {
      message = 'API error ' + error.status + ': ' + (error.message || error.statusText);
    }
    return throwError(message);
  }
}
```

## 3) Recipe: component loading/error flow with subscription

```typescript
// users.component.ts
import { Component, OnInit } from '@angular/core';
import { finalize } from 'rxjs/operators';
import { User, UsersService } from './users.service';

@Component({
  selector: 'app-users',
  template: `
    <button (click)="reload()">Reload</button>

    <p *ngIf="loading">Loading users...</p>
    <p *ngIf="errorMessage" class="error">{{ errorMessage }}</p>

    <ul *ngIf="!loading && !errorMessage">
      <li *ngFor="let user of users">{{ user.name }} ({{ user.email }})</li>
    </ul>
  `
})
export class UsersComponent implements OnInit {
  users: User[] = [];
  loading = false;
  errorMessage = '';

  constructor(private usersService: UsersService) {}

  ngOnInit(): void {
    this.reload();
  }

  reload(): void {
    this.loading = true;
    this.errorMessage = '';

    this.usersService.listUsers('', 1).pipe(
      finalize(() => this.loading = false)
    ).subscribe(
      data => this.users = data,
      err => this.errorMessage = err
    );
  }
}
```

## 4) Recipe: class-based interceptors with `HTTP_INTERCEPTORS`

```typescript
// auth.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest
} from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = localStorage.getItem('token');
    if (!token) {
      return next.handle(req);
    }

    const authReq = req.clone({
      setHeaders: { Authorization: 'Bearer ' + token }
    });

    return next.handle(authReq);
  }
}
```

```typescript
// api-error.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpErrorResponse,
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest
} from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError } from 'rxjs/operators';

@Injectable()
export class ApiErrorInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 401) {
          console.error('Unauthorized request:', req.url);
        }
        return throwError(error);
      })
    );
  }
}
```

```typescript
// app.module.ts
import { HTTP_INTERCEPTORS } from '@angular/common/http';

@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ApiErrorInterceptor, multi: true }
  ]
})
export class AppModule {}
```

## 5) Quick request options recipes

```typescript
// Query params
const params = new HttpParams().set('status', 'active').set('page', '2');
this.http.get('/api/orders', { params: params });

// Custom headers
const headers = new HttpHeaders().set('Content-Type', 'application/json');
this.http.post('/api/orders', body, { headers: headers });

// Full response (status + headers + body)
this.http.get<User[]>('/api/users', { observe: 'response' });
```

Use this pattern in Angular 8: services return `Observable<T>`, components decide when to `subscribe`, and cross-cutting concerns live in interceptors.
