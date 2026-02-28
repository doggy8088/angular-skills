---
name: angular-signals
description: Implement Angular 11 reactive state with RxJS (BehaviorSubject, Observable selectors, async pipe) as the Angular 11-safe alternative to signals. Use for shared service state, derived state, side effects, and reactive UI flows. Triggers on state management questions, converting imperative state to RxJS streams, or replacing signal-style patterns in Angular 11 projects.
---

# Angular 11 Reactive State (RxJS)

Angular 11 does not include `signal()`, `computed()`, `linkedSignal()`, or `effect()`.
Use RxJS (`BehaviorSubject`, `Subject`, `Observable`) for reactive state management.

## Core RxJS State APIs

### BehaviorSubject - writable state

```typescript
import { BehaviorSubject } from 'rxjs';

const count$ = new BehaviorSubject<number>(0);

// Read current value synchronously
console.log(count$.value); // 0

// Push a new value
count$.next(5);

// Update from current value
count$.next(count$.value + 1);
```

### Derived state with selectors

```typescript
import { BehaviorSubject, combineLatest } from 'rxjs';
import { distinctUntilChanged, map } from 'rxjs/operators';

interface Todo {
  id: string;
  text: string;
  done: boolean;
}

const todosSubject = new BehaviorSubject<Todo[]>([]);
const filterSubject = new BehaviorSubject<'all' | 'active' | 'done'>('all');

const todos$ = todosSubject.asObservable();
const filter$ = filterSubject.asObservable();

const filteredTodos$ = combineLatest([todos$, filter$]).pipe(
  map(([todos, filter]) => {
    if (filter === 'active') return todos.filter(t => !t.done);
    if (filter === 'done') return todos.filter(t => t.done);
    return todos;
  })
);

const remainingCount$ = todos$.pipe(
  map(todos => todos.filter(t => !t.done).length),
  distinctUntilChanged()
);
```

## Service State Pattern (Angular 11-safe)

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject } from 'rxjs';
import { distinctUntilChanged, map } from 'rxjs/operators';

interface AuthState {
  user: User | null;
  loading: boolean;
}

@Injectable({ providedIn: 'root' })
export class AuthStateService {
  private readonly stateSubject = new BehaviorSubject<AuthState>({
    user: null,
    loading: false
  });

  readonly state$ = this.stateSubject.asObservable();
  readonly user$ = this.state$.pipe(map(state => state.user), distinctUntilChanged());
  readonly loading$ = this.state$.pipe(map(state => state.loading), distinctUntilChanged());
  readonly isAuthenticated$ = this.user$.pipe(map(user => !!user));

  setUser(user: User | null): void {
    this.patchState({ user });
  }

  setLoading(loading: boolean): void {
    this.patchState({ loading });
  }

  logout(): void {
    this.patchState({ user: null, loading: false });
  }

  private patchState(patch: Partial<AuthState>): void {
    this.stateSubject.next({
      ...this.stateSubject.value,
      ...patch
    });
  }
}
```

## Component Integration with async pipe

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-auth-status',
  template: `
    <ng-container *ngIf="authState.user$ | async as user; else loggedOut">
      <p>Welcome, {{ user.name }}</p>
      <button type="button" (click)="authState.logout()">Logout</button>
    </ng-container>

    <ng-template #loggedOut>
      <p>Not signed in</p>
    </ng-template>
  `
})
export class AuthStatusComponent {
  constructor(public authState: AuthStateService) {}
}
```

Prefer `async` pipe in templates to avoid manual subscriptions where possible.

## Side Effects and API calls

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable, of } from 'rxjs';
import { catchError, finalize, tap } from 'rxjs/operators';

interface UsersState {
  users: User[];
  loading: boolean;
  error: string | null;
}

@Injectable({ providedIn: 'root' })
export class UsersStateService {
  private readonly stateSubject = new BehaviorSubject<UsersState>({
    users: [],
    loading: false,
    error: null
  });

  readonly state$ = this.stateSubject.asObservable();

  constructor(private http: HttpClient) {}

  loadUsers(): Observable<User[]> {
    this.patchState({ loading: true, error: null });

    return this.http.get<User[]>('/api/users').pipe(
      tap(users => this.patchState({ users })),
      catchError(() => {
        this.patchState({ error: 'Failed to load users' });
        return of([]);
      }),
      finalize(() => this.patchState({ loading: false }))
    );
  }

  private patchState(patch: Partial<UsersState>): void {
    this.stateSubject.next({ ...this.stateSubject.value, ...patch });
  }
}
```

## Subscription cleanup pattern

```typescript
import { FormControl } from '@angular/forms';
import { OnDestroy, OnInit } from '@angular/core';
import { Subject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';

export class SearchComponent implements OnInit, OnDestroy {
  searchControl = new FormControl('');
  private readonly destroy$ = new Subject<void>();

  ngOnInit(): void {
    this.searchControl.valueChanges
      .pipe(takeUntil(this.destroy$))
      .subscribe(query => this.runSearch(query));
  }

  private runSearch(query: string): void {
    console.log(query);
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

## Angular 11 compatibility rules

- Use constructor DI, `BehaviorSubject`/`Observable`, and `async` pipe for reactive state.
- Use `*ngIf`/`*ngFor` for template control flow.
- Do not use `signal()`, `computed()`, `linkedSignal()`, `effect()`, `toSignal()`, `toObservable()`, or `resource()` APIs in Angular 11.
