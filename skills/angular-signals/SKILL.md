---
name: angular-signals
description: Angular 15-compatible reactive state management with RxJS. Use for feature state services and derived view models with BehaviorSubject, combineLatest, map, shareReplay, and async pipe.
---

# Angular 15 Reactive State (RxJS)

Angular 15 does **not** include the Signals API.
Use RxJS streams and the `async` pipe for reactive state.

## Core Store Pattern with BehaviorSubject

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject, combineLatest } from 'rxjs';
import { map, shareReplay } from 'rxjs/operators';

interface Todo {
  id: string;
  text: string;
  done: boolean;
}

type Filter = 'all' | 'active' | 'done';

interface TodoState {
  todos: Todo[];
  filter: Filter;
  newTodoText: string;
}

const initialState: TodoState = {
  todos: [],
  filter: 'all',
  newTodoText: '',
};

@Injectable({ providedIn: 'root' })
export class TodoStateService {
  private readonly stateSubject = new BehaviorSubject<TodoState>(initialState);
  readonly state$ = this.stateSubject.asObservable();

  readonly todos$ = this.state$.pipe(
    map((state) => state.todos),
    shareReplay({ bufferSize: 1, refCount: true })
  );

  readonly filter$ = this.state$.pipe(
    map((state) => state.filter),
    shareReplay({ bufferSize: 1, refCount: true })
  );

  readonly newTodoText$ = this.state$.pipe(
    map((state) => state.newTodoText),
    shareReplay({ bufferSize: 1, refCount: true })
  );

  readonly filteredTodos$ = combineLatest([this.todos$, this.filter$]).pipe(
    map(([todos, filter]) => {
      switch (filter) {
        case 'active':
          return todos.filter((todo) => !todo.done);
        case 'done':
          return todos.filter((todo) => todo.done);
        default:
          return todos;
      }
    }),
    shareReplay({ bufferSize: 1, refCount: true })
  );

  readonly remainingCount$ = this.todos$.pipe(
    map((todos) => todos.filter((todo) => !todo.done).length),
    shareReplay({ bufferSize: 1, refCount: true })
  );

  readonly vm$ = combineLatest([
    this.filteredTodos$,
    this.remainingCount$,
    this.newTodoText$,
    this.filter$,
  ]).pipe(
    map(([filteredTodos, remainingCount, newTodoText, filter]) => ({
      filteredTodos,
      remainingCount,
      newTodoText,
      filter,
    })),
    shareReplay({ bufferSize: 1, refCount: true })
  );

  updateNewTodoText(newTodoText: string): void {
    this.patchState({ newTodoText });
  }

  setFilter(filter: Filter): void {
    this.patchState({ filter });
  }

  addTodo(): void {
    const state = this.stateSubject.value;
    const text = state.newTodoText.trim();

    if (!text) {
      return;
    }

    this.patchState({
      todos: [...state.todos, { id: String(Date.now()), text, done: false }],
      newTodoText: '',
    });
  }

  toggleTodo(id: string): void {
    const state = this.stateSubject.value;
    this.patchState({
      todos: state.todos.map((todo) =>
        todo.id === id ? { ...todo, done: !todo.done } : todo
      ),
    });
  }

  private patchState(patch: Partial<TodoState>): void {
    this.stateSubject.next({
      ...this.stateSubject.value,
      ...patch,
    });
  }
}
```

## Component + async Pipe

```typescript
@Component({
  selector: 'app-todo-list',
  templateUrl: './todo-list.component.html',
})
export class TodoListComponent {
  constructor(public readonly todoState: TodoStateService) {}

  onAdd(): void {
    this.todoState.addTodo();
  }

  onToggle(id: string): void {
    this.todoState.toggleTodo(id);
  }
}
```

```html
<ng-container *ngIf="todoState.vm$ | async as vm">
  <input
    [ngModel]="vm.newTodoText"
    (ngModelChange)="todoState.updateNewTodoText($event)"
    placeholder="Add a todo"
  />

  <button (click)="onAdd()" [disabled]="!vm.newTodoText.trim()">Add</button>

  <button (click)="todoState.setFilter('all')">All</button>
  <button (click)="todoState.setFilter('active')">Active</button>
  <button (click)="todoState.setFilter('done')">Done</button>

  <ul>
    <li *ngFor="let todo of vm.filteredTodos">
      <label>
        <input type="checkbox" [checked]="todo.done" (change)="onToggle(todo.id)" />
        {{ todo.text }}
      </label>
    </li>
  </ul>

  <p>{{ vm.remainingCount }} remaining</p>
</ng-container>
```

## Side Effects in Angular 15

Use RxJS subscriptions for effects and always clean them up.

```typescript
import { Component, OnDestroy, OnInit } from '@angular/core';
import { FormControl } from '@angular/forms';
import { Subject } from 'rxjs';
import { debounceTime, distinctUntilChanged, switchMap, takeUntil } from 'rxjs/operators';

@Component({
  selector: 'app-search',
  template: `
    <input [formControl]="queryControl" />
    <pre>{{ results | json }}</pre>
  `,
})
export class SearchComponent implements OnInit, OnDestroy {
  readonly queryControl = new FormControl('');
  results: Result[] = [];

  private readonly destroy$ = new Subject<void>();

  constructor(private readonly api: SearchApiService) {}

  ngOnInit(): void {
    this.queryControl.valueChanges
      .pipe(
        debounceTime(300),
        distinctUntilChanged(),
        switchMap((query) => this.api.search(query ?? '')),
        takeUntil(this.destroy$)
      )
      .subscribe((results) => {
        this.results = results;
      });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

## Signal-to-RxJS Mental Mapping for Angular 15

| Signals concept | Angular 15 equivalent |
|---|---|
| Local writable state | `BehaviorSubject<T>` |
| Derived state | `source$.pipe(map(...), shareReplay(1))` |
| Combining derived values | `combineLatest([...]).pipe(map(...))` |
| Side effects | `observable$.subscribe(...)` with cleanup |
| Template reads | `observable$ | async` |

For advanced RxJS patterns, see [references/signal-patterns.md](references/signal-patterns.md).
