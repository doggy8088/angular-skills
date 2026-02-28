---
name: angular-signals
description: Implement reactive state management in Angular 8 with RxJS. Use for BehaviorSubject and Subject state/event streams, combineLatest view models, shareReplay caching, async pipe template binding, and facade service architecture.
---

# Angular 8 Reactive State Patterns (RxJS)

Angular 8 uses RxJS as the primary reactive model. Build state with observables and keep UI bindings in templates through `async` pipe.

## Core stream primitives

### BehaviorSubject for state

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class CounterStore {
  private readonly countSubject = new BehaviorSubject<number>(0);
  readonly count$ = this.countSubject.asObservable();

  increment(): void {
    this.countSubject.next(this.countSubject.getValue() + 1);
  }

  reset(): void {
    this.countSubject.next(0);
  }
}
```

Use `BehaviorSubject` when new subscribers must immediately receive the latest state snapshot.

### Subject for events/actions

```typescript
import { Subject } from 'rxjs';

readonly refreshRequested$ = new Subject<void>();
readonly saveClicked$ = new Subject<FormValue>();
```

Use `Subject` for fire-and-forget events (button clicks, manual refresh, retry).

## Compose derived state with combineLatest

```typescript
import { combineLatest } from 'rxjs';
import { map, shareReplay } from 'rxjs/operators';

readonly vm$ = combineLatest([
  this.todos$,
  this.filter$,
  this.loading$,
  this.error$
]).pipe(
  map(([todos, filter, loading, error]) => ({
    todos: filter === 'all' ? todos : todos.filter(t => filter === 'done' ? t.done : !t.done),
    loading,
    error
  })),
  shareReplay(1)
);
```

Use a single `vm$` stream for template consumption to keep components simple.

## Facade service pattern (recommended)

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { BehaviorSubject, Subject, combineLatest } from 'rxjs';
import { finalize, map, shareReplay } from 'rxjs/operators';

export interface Todo {
  id: number;
  text: string;
  done: boolean;
}

@Injectable({ providedIn: 'root' })
export class TodosFacade {
  private readonly todosSubject = new BehaviorSubject<Todo[]>([]);
  private readonly filterSubject = new BehaviorSubject<'all' | 'active' | 'done'>('all');
  private readonly loadingSubject = new BehaviorSubject<boolean>(false);
  private readonly errorSubject = new BehaviorSubject<string | null>(null);
  private readonly refreshSubject = new Subject<void>();

  readonly todos$ = this.todosSubject.asObservable();
  readonly filter$ = this.filterSubject.asObservable();
  readonly loading$ = this.loadingSubject.asObservable();
  readonly error$ = this.errorSubject.asObservable();
  readonly refresh$ = this.refreshSubject.asObservable();

  readonly filteredTodos$ = combineLatest([this.todos$, this.filter$]).pipe(
    map(([todos, filter]) => {
      if (filter === 'active') {
        return todos.filter(t => !t.done);
      }
      if (filter === 'done') {
        return todos.filter(t => t.done);
      }
      return todos;
    }),
    shareReplay(1)
  );

  readonly remainingCount$ = this.todos$.pipe(
    map(todos => todos.filter(t => !t.done).length),
    shareReplay(1)
  );

  constructor(private http: HttpClient) {}

  loadTodos(): void {
    this.loadingSubject.next(true);
    this.errorSubject.next(null);

    this.http.get<Todo[]>('/api/todos').pipe(
      finalize(() => this.loadingSubject.next(false))
    ).subscribe(
      todos => this.todosSubject.next(todos),
      () => this.errorSubject.next('Failed to load todos.')
    );
  }

  refresh(): void {
    this.refreshSubject.next();
    this.loadTodos();
  }

  setFilter(filter: 'all' | 'active' | 'done'): void {
    this.filterSubject.next(filter);
  }

  toggleTodo(id: number): void {
    const nextTodos = this.todosSubject.getValue().map(todo =>
      todo.id === id ? { ...todo, done: !todo.done } : todo
    );
    this.todosSubject.next(nextTodos);
  }
}
```

Keep mutation logic inside the facade; expose read-only streams to components.

## Component consumption with async pipe

```typescript
import { Component } from '@angular/core';
import { combineLatest } from 'rxjs';
import { map } from 'rxjs/operators';
import { TodosFacade } from './todos.facade';

@Component({
  selector: 'app-todo-list',
  template: `
    <ng-container *ngIf="vm$ | async as vm">
      <button (click)="reload()" [disabled]="vm.loading">Reload</button>

      <p *ngIf="vm.error">{{ vm.error }}</p>

      <ul>
        <li *ngFor="let todo of vm.todos">
          <label>
            <input type="checkbox" [checked]="todo.done" (change)="toggle(todo.id)">
            {{ todo.text }}
          </label>
        </li>
      </ul>

      <small>{{ vm.remaining }} remaining</small>
    </ng-container>
  `
})
export class TodoListComponent {
  readonly vm$ = combineLatest([
    this.todosFacade.filteredTodos$,
    this.todosFacade.remainingCount$,
    this.todosFacade.loading$,
    this.todosFacade.error$
  ]).pipe(
    map(([todos, remaining, loading, error]) => ({ todos, remaining, loading, error }))
  );

  constructor(private todosFacade: TodosFacade) {
    this.todosFacade.loadTodos();
  }

  reload(): void {
    this.todosFacade.refresh();
  }

  toggle(id: number): void {
    this.todosFacade.toggleTodo(id);
  }
}
```

Prefer `async` pipe over manual subscriptions for rendering.

## Subscription lifecycle for imperative flows

Use `takeUntil` when subscription side effects are required in a component:

```typescript
private readonly destroy$ = new Subject<void>();

ngOnInit(): void {
  this.route.params.pipe(
    takeUntil(this.destroy$)
  ).subscribe(params => {
    this.todosFacade.setFilter(params.filter || 'all');
  });
}

ngOnDestroy(): void {
  this.destroy$.next();
  this.destroy$.complete();
}
```

## Angular 8 RxJS checklist

- Keep business logic in facade services.
- Expose `Observable` properties, keep `Subject` and `BehaviorSubject` private.
- Build a `vm$` stream with `combineLatest` for component templates.
- Use `shareReplay(1)` for reused computed streams.
- Render with `async` pipe whenever possible.
- Guard manual subscriptions with `takeUntil` and `ngOnDestroy`.
