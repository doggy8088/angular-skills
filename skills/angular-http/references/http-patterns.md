# Angular HTTP Patterns

## Table of Contents
- [Service Layer Pattern](#service-layer-pattern)
- [Caching Strategies](#caching-strategies)
- [Request Cancellation](#request-cancellation)
- [Pagination](#pagination)
- [Testing HTTP](#testing-http)

## Service Layer Pattern

Encapsulate all API details in services:

```typescript
@Injectable({ providedIn: 'root' })
export class UserApi {
  private http = inject(HttpClient);
  private baseUrl = '/api/users';

  list(params?: { page?: number; q?: string }) {
    return this.http.get<User[]>(this.baseUrl, {
      params: {
        page: String(params?.page ?? 1),
        q: params?.q ?? '',
      },
    });
  }

  byId(id: string) {
    return this.http.get<User>(`${this.baseUrl}/${id}`);
  }

  create(payload: CreateUserRequest) {
    return this.http.post<User>(this.baseUrl, payload);
  }

  update(id: string, payload: UpdateUserRequest) {
    return this.http.patch<User>(`${this.baseUrl}/${id}`, payload);
  }
}
```

## Caching Strategies

### shareReplay Cache

```typescript
@Injectable({ providedIn: 'root' })
export class SettingsApi {
  private http = inject(HttpClient);

  private settings$ = this.http
    .get<AppSettings>('/api/settings')
    .pipe(shareReplay({ bufferSize: 1, refCount: true }));

  getSettings() {
    return this.settings$;
  }
}
```

### Signal Cache for Entity Lookups

```typescript
private cache = signal(new Map<string, User>());

setUser(user: User) {
  this.cache.update(current => {
    const next = new Map(current);
    next.set(user.id, user);
    return next;
  });
}

getUserFromCache(id: string) {
  return this.cache().get(id) ?? null;
}
```

## Request Cancellation

Use `switchMap` when request parameters change frequently:

```typescript
query = signal('');

results = toSignal(
  toObservable(this.query).pipe(
    debounceTime(250),
    distinctUntilChanged(),
    switchMap(q => this.http.get<SearchResult[]>('/api/search', { params: { q } }))
  ),
  { initialValue: [] as SearchResult[] }
);
```

## Pagination

```typescript
page = signal(1);

users = toSignal(
  toObservable(this.page).pipe(
    switchMap(page => this.userApi.list({ page }))
  ),
  { initialValue: [] as User[] }
);

nextPage() {
  this.page.update(value => value + 1);
}
```

## Testing HTTP

```typescript
it('sends auth header', () => {
  service.getUsers().subscribe();

  const req = httpMock.expectOne('/api/users');
  expect(req.request.headers.get('Authorization')).toBe('Bearer token');
});
```
