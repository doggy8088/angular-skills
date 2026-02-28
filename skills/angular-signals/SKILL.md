---
name: angular-signals
description: Manage application state in Angular 13 using RxJS patterns (BehaviorSubject, Observable, async pipe, and derived streams). Use for service-based state stores, selector streams, and template binding without manual subscriptions.
---

# Angular 13 State Management (RxJS)

Angular 13 apps should use RxJS-based state management patterns. `signal()`, `linkedSignal()`, and `resource()` are modern APIs and are not Angular 13 defaults.

## Core Store Pattern with BehaviorSubject

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable } from 'rxjs';
import { map, distinctUntilChanged } from 'rxjs/operators';

interface Todo {
  id: string;
  text: string;
  done: boolean;
}

interface TodoState {
  items: Todo[];
  filter: 'all' | 'active' | 'done';
  loading: boolean;
}

@Injectable({ providedIn: 'root' })
export class TodoStore {
  private readonly stateSubject = new BehaviorSubject<TodoState>({
    items: [],
    filter: 'all',
    loading: false,
  });

  readonly state$: Observable<TodoState> = this.stateSubject.asObservable();

  readonly items$ = this.state$.pipe(
    map(state => state.items),
    distinctUntilChanged()
  );

  readonly filter$ = this.state$.pipe(
    map(state => state.filter),
    distinctUntilChanged()
  );

  readonly visibleItems$ = this.state$.pipe(
    map(state => {
      if (state.filter === 'active') return state.items.filter(item => !item.done);
      if (state.filter === 'done') return state.items.filter(item => item.done);
      return state.items;
    })
  );

  readonly remainingCount$ = this.items$.pipe(
    map(items => items.filter(item => !item.done).length)
  );

  private patchState(partial: Partial<TodoState>): void {
    this.stateSubject.next({ ...this.stateSubject.value, ...partial });
  }

  setFilter(filter: 'all' | 'active' | 'done'): void {
    this.patchState({ filter });
  }

  addTodo(text: string): void {
    const trimmed = text.trim();
    if (!trimmed) return;

    const nextItem: Todo = {
      id: Date.now().toString(),
      text: trimmed,
      done: false,
    };

    this.patchState({ items: [...this.stateSubject.value.items, nextItem] });
  }

  toggleTodo(id: string): void {
    const items = this.stateSubject.value.items.map(item =>
      item.id === id ? { ...item, done: !item.done } : item
    );
    this.patchState({ items });
  }
}
```

## Component Consumption with async pipe

```typescript
import { Component } from '@angular/core';
import { Observable } from 'rxjs';

@Component({
  selector: 'app-todo-list',
  template: `
    <button type="button" (click)="setFilter('all')">All</button>
    <button type="button" (click)="setFilter('active')">Active</button>
    <button type="button" (click)="setFilter('done')">Done</button>

    <p>Remaining: {{ remainingCount$ | async }}</p>

    <ul>
      <li *ngFor="let item of (visibleItems$ | async)">
        <label>
          <input
            type="checkbox"
            [checked]="item.done"
            (change)="toggle(item.id)"
          />
          {{ item.text }}
        </label>
      </li>
    </ul>
  `,
})
export class TodoListComponent {
  visibleItems$: Observable<Todo[]>;
  remainingCount$: Observable<number>;

  constructor(private readonly todoStore: TodoStore) {
    this.visibleItems$ = this.todoStore.visibleItems$;
    this.remainingCount$ = this.todoStore.remainingCount$;
  }

  setFilter(filter: 'all' | 'active' | 'done'): void {
    this.todoStore.setFilter(filter);
  }

  toggle(id: string): void {
    this.todoStore.toggleTodo(id);
  }
}
```

## Derived Streams and View Models

Use derived Observables to keep templates simple and avoid imperative state reads.

```typescript
import { combineLatest } from 'rxjs';
import { map } from 'rxjs/operators';

readonly vm$ = combineLatest([this.visibleItems$, this.remainingCount$, this.filter$]).pipe(
  map(([items, remaining, filter]) => ({
    items,
    remaining,
    filter,
    hasItems: items.length > 0,
  }))
);
```

Template usage:

```html
<ng-container *ngIf="vm$ | async as vm">
  <p>{{ vm.remaining }} remaining</p>
  <p *ngIf="!vm.hasItems">No items</p>
</ng-container>
```

## Side Effects and API Flows

For async state updates, keep side effects in services and expose Observable state.

```typescript
loadTodos(): void {
  this.patchState({ loading: true });

  this.http.get<Todo[]>('/api/todos').pipe(
    finalize(() => this.patchState({ loading: false }))
  ).subscribe({
    next: items => this.patchState({ items }),
    error: () => this.patchState({ items: [] }),
  });
}
```

## Do not use in Angular 13

These are newer Angular features and are not Angular 13 defaults:
- Signals APIs: `signal()`, `computed()`, `effect()`, `linkedSignal()`
- Resource APIs: `resource()`, `httpResource()`
- Signal forms APIs from `@angular/forms/signals`
- Built-in template control flow: `@if`, `@for`, `@switch` (use structural directives instead)
- Standalone/bootstrap APIs introduced after Angular 13 (`bootstrapApplication`, `ApplicationConfig`, `input()`, `output()`)
