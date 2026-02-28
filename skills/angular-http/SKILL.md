---
name: angular-http
description: Implement HTTP data fetching in Angular 16 using HttpClient and RxJS. Use for API calls, request/response handling, loading and error states, cancellation, and interceptors.
---

# Angular HTTP & Data Fetching (Angular 16)

In Angular 16, use `HttpClient` + RxJS as the primary data-fetching approach.

## Setup

```typescript
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor, errorInterceptor])
    ),
  ],
};
```

## Typed API Service

```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class UsersApi {
  private http = inject(HttpClient);

  getUsers(page = 1): Observable<User[]> {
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

  getUsersByQuery(query: string): Observable<User[]> {
    const params = new HttpParams().set('q', query);
    return this.http.get<User[]>('/api/users/search', { params });
  }
}
```

## Component Pattern with Async Pipe

```typescript
import { CommonModule } from '@angular/common';
import { Component, inject } from '@angular/core';

@Component({
  selector: 'app-users-page',
  standalone: true,
  imports: [CommonModule],
  template: `
    <ng-container *ngIf="users$ | async as users; else loadingTpl">
      <ul>
        <li *ngFor="let user of users">{{ user.name }}</li>
      </ul>
    </ng-container>

    <ng-template #loadingTpl>
      <p>Loading users...</p>
    </ng-template>
  `,
})
export class UsersPageComponent {
  private api = inject(UsersApi);
  users$ = this.api.getUsers();
}
```

## Loading and Error State in Component

```typescript
import { CommonModule } from '@angular/common';
import { Component, inject, signal } from '@angular/core';
import { HttpErrorResponse } from '@angular/common/http';
import { EMPTY } from 'rxjs';
import { catchError, finalize } from 'rxjs/operators';

@Component({
  selector: 'app-users-loader',
  standalone: true,
  imports: [CommonModule],
  template: `
    <button (click)="loadUsers()" [disabled]="loading()">Reload</button>

    <p *ngIf="loading()">Loading...</p>
    <p *ngIf="error()">{{ error() }}</p>

    <ul>
      <li *ngFor="let user of users()">{{ user.name }}</li>
    </ul>
  `,
})
export class UsersLoaderComponent {
  private api = inject(UsersApi);

  loading = signal(false);
  error = signal<string | null>(null);
  users = signal<User[]>([]);

  loadUsers(): void {
    this.loading.set(true);
    this.error.set(null);

    this.api.getUsers().pipe(
      catchError((err: HttpErrorResponse) => {
        this.error.set(err.error?.message ?? 'Failed to load users');
        return EMPTY;
      }),
      finalize(() => this.loading.set(false))
    ).subscribe(users => this.users.set(users));
  }
}
```

## Request Cancellation and Search

```typescript
import { CommonModule } from '@angular/common';
import { Component, inject } from '@angular/core';
import { Subject } from 'rxjs';
import { debounceTime, distinctUntilChanged, switchMap } from 'rxjs/operators';

@Component({
  selector: 'app-user-search',
  standalone: true,
  imports: [CommonModule],
  template: `
    <input (input)="onQueryChange($any($event.target).value)" placeholder="Search users" />
    <ul>
      <li *ngFor="let user of results$ | async">{{ user.name }}</li>
    </ul>
  `,
})
export class UserSearchComponent {
  private api = inject(UsersApi);
  private query$ = new Subject<string>();

  results$ = this.query$.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap(query => this.api.getUsersByQuery(query))
  );

  onQueryChange(query: string): void {
    this.query$.next(query);
  }
}
```

## Interceptors (Functional)

```typescript
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import { catchError, throwError } from 'rxjs';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthStore).token();
  if (!token) return next(req);

  return next(req.clone({
    setHeaders: { Authorization: `Bearer ${token}` },
  }));
};

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);

  return next(req).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status === 401) {
        router.navigate(['/login']);
      }
      return throwError(() => error);
    })
  );
};
```

## Retry and Error Mapping

```typescript
import { HttpErrorResponse } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError, retry } from 'rxjs/operators';

getUser(id: string): Observable<User> {
  return this.http.get<User>(`/api/users/${id}`).pipe(
    retry(2),
    catchError((error: HttpErrorResponse) => {
      const message = error.error?.message ?? `Request failed (${error.status})`;
      return throwError(() => new Error(message));
    })
  );
}
```

## SSR-Safe Data Reuse with TransferState

```typescript
import { Injectable, PLATFORM_ID, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { TransferState, makeStateKey } from '@angular/platform-browser';
import { isPlatformServer } from '@angular/common';
import { Observable, of } from 'rxjs';
import { tap } from 'rxjs/operators';

const USERS_KEY = makeStateKey<User[]>('users');

@Injectable({ providedIn: 'root' })
export class UsersSsrApi {
  private http = inject(HttpClient);
  private transferState = inject(TransferState);
  private platformId = inject(PLATFORM_ID);

  getUsers(): Observable<User[]> {
    if (this.transferState.hasKey(USERS_KEY)) {
      const cached = this.transferState.get(USERS_KEY, []);
      this.transferState.remove(USERS_KEY);
      return of(cached);
    }

    return this.http.get<User[]>('/api/users').pipe(
      tap(users => {
        if (isPlatformServer(this.platformId)) {
          this.transferState.set(USERS_KEY, users);
        }
      })
    );
  }
}
```

## Practical Rules

- Keep network logic in services; keep components focused on view state.
- Use RxJS operators (`switchMap`, `catchError`, `retry`, `finalize`) for flow control.
- Prefer `async` pipe when possible to avoid manual subscription cleanup.
- Use `TransferState` for SSR/hydration-safe data reuse when the same request runs on server and client.
