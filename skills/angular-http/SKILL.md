---
name: angular-http
description: Implement HTTP data access in Angular 9 with HttpClient, RxJS operators, and class-based interceptors.
---

# Angular HTTP (Angular 9)

Use `HttpClient` for API communication in Angular 9 projects.

## HttpClient Setup

```typescript
import { HttpClientModule } from '@angular/common/http';
import { NgModule } from '@angular/core';

@NgModule({
  imports: [HttpClientModule]
})
export class CoreModule {}
```

## Service Methods

```typescript
import { HttpClient, HttpParams } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class UserApiService {
  constructor(private readonly http: HttpClient) {}

  listUsers(page: number): Observable<User[]> {
    const params = new HttpParams().set('page', String(page));
    return this.http.get<User[]>('/api/users', { params });
  }

  getUser(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }

  createUser(payload: CreateUserDto): Observable<User> {
    return this.http.post<User>('/api/users', payload);
  }

  updateUser(id: string, payload: UpdateUserDto): Observable<User> {
    return this.http.put<User>(`/api/users/${id}`, payload);
  }

  deleteUser(id: string): Observable<void> {
    return this.http.delete<void>(`/api/users/${id}`);
  }
}
```

## Error Handling and Retry

```typescript
import { HttpErrorResponse } from '@angular/common/http';
import { throwError } from 'rxjs';
import { catchError, retry } from 'rxjs/operators';

getUser(id: string): Observable<User> {
  return this.http.get<User>(`/api/users/${id}`).pipe(
    retry(2),
    catchError((error: HttpErrorResponse) => {
      const message = error.error?.message || `Request failed (${error.status})`;
      return throwError(message);
    })
  );
}
```

## Class-Based Interceptor

```typescript
import {
  HTTP_INTERCEPTORS,
  HttpEvent,
  HttpHandler,
  HttpInterceptor,
  HttpRequest
} from '@angular/common/http';
import { Injectable, NgModule } from '@angular/core';
import { Observable } from 'rxjs';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    const token = localStorage.getItem('token');
    if (!token) {
      return next.handle(req);
    }

    const authReq = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` }
    });

    return next.handle(authReq);
  }
}

@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }
  ]
})
export class HttpInterceptorsModule {}
```

## Component Usage with async Pipe

```typescript
@Component({
  selector: 'app-user-list',
  template: `
    <ul *ngIf="users$ | async as users">
      <li *ngFor="let user of users">{{ user.name }}</li>
    </ul>
  `
})
export class UserListComponent {
  users$ = this.userApi.listUsers(1);

  constructor(private readonly userApi: UserApiService) {}
}
```

For advanced HTTP patterns, see [references/http-patterns.md](references/http-patterns.md).

