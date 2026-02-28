---
name: angular-http
description: Implement HTTP data access in Angular 10 with HttpClient, RxJS operators, and class-based interceptors.
---

# Angular HTTP (Angular 10)

Use `HttpClientModule` + `HttpClient` for API communication in Angular 10 projects.

## Module Setup

```typescript
@NgModule({
  imports: [BrowserModule, HttpClientModule]
})
export class AppModule {}
```

## HTTP Service Pattern

```typescript
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }

  getUser(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }

  createUser(payload: Partial<User>): Observable<User> {
    return this.http.post<User>('/api/users', payload);
  }

  updateUser(id: string, payload: Partial<User>): Observable<User> {
    return this.http.put<User>(`/api/users/${id}`, payload);
  }

  deleteUser(id: string): Observable<void> {
    return this.http.delete<void>(`/api/users/${id}`);
  }
}
```

## Error Handling and Retry

```typescript
getUsersWithRetry(): Observable<User[]> {
  return this.http.get<User[]>('/api/users').pipe(
    retry(2),
    catchError((error: HttpErrorResponse) => {
      console.error('Request failed', error);
      return throwError(error);
    })
  );
}
```

## Class-based Interceptor

```typescript
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private authService: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = this.authService.getToken();

    if (!token) {
      return next.handle(req);
    }

    const cloned = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` }
    });

    return next.handle(cloned);
  }
}
```

```typescript
@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true }
  ]
})
export class AppModule {}
```

## Component Loading State

```typescript
state: 'idle' | 'loading' | 'ready' | 'error' = 'idle';
users: User[] = [];
errorMessage = '';

load(): void {
  this.state = 'loading';
  this.userService.getUsers().subscribe(
    users => {
      this.users = users;
      this.state = 'ready';
    },
    () => {
      this.errorMessage = 'Could not load users';
      this.state = 'error';
    }
  );
}
```
