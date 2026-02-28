---
name: angular-signals
description: Angular 14 state management guidance with RxJS, BehaviorSubject, and async pipe. Use when building reactive state in Angular 14 applications where Signals APIs are out of scope.
---

# Angular 14 State Management (Signals Out of Scope)

This skill targets **Angular 14**.
Use RxJS streams and `BehaviorSubject` for reactive state.
Signals are from newer Angular versions and are **out of scope** for Angular 14 guidance.

## Recommended Pattern

- Keep mutable state in services.
- Expose read-only `Observable` streams (`state$`, `vm$`).
- Update state through explicit methods.
- Bind with the `async` pipe in templates to avoid manual subscriptions.
- Prefer `ChangeDetectionStrategy.OnPush` for predictable updates.

## Service Store Example (Angular 14)

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject, map } from 'rxjs';

interface Todo {
  id: string;
  text: string;
  done: boolean;
}

interface TodoState {
  todos: Todo[];
  filter: 'all' | 'active' | 'done';
}

@Injectable({ providedIn: 'root' })
export class TodoStore {
  private readonly initialState: TodoState = {
    todos: [],
    filter: 'all',
  };

  private readonly stateSubject = new BehaviorSubject<TodoState>(this.initialState);
  readonly state$ = this.stateSubject.asObservable();

  readonly todos$ = this.state$.pipe(map(state => state.todos));
  readonly visibleTodos$ = this.state$.pipe(
    map(({ todos, filter }) => {
      if (filter === 'active') return todos.filter(todo => !todo.done);
      if (filter === 'done') return todos.filter(todo => todo.done);
      return todos;
    })
  );
  readonly remainingCount$ = this.todos$.pipe(
    map(todos => todos.filter(todo => !todo.done).length)
  );

  addTodo(text: string): void {
    const trimmed = text.trim();
    if (!trimmed) return;

    const next: Todo = { id: Date.now().toString(), text: trimmed, done: false };
    this.patch({ todos: [...this.stateSubject.value.todos, next] });
  }

  toggleTodo(id: string): void {
    const todos = this.stateSubject.value.todos.map(todo =>
      todo.id === id ? { ...todo, done: !todo.done } : todo
    );
    this.patch({ todos });
  }

  setFilter(filter: TodoState['filter']): void {
    this.patch({ filter });
  }

  private patch(partial: Partial<TodoState>): void {
    this.stateSubject.next({ ...this.stateSubject.value, ...partial });
  }
}
```

## Component Integration with `async` Pipe

```typescript
import { ChangeDetectionStrategy, Component } from '@angular/core';
import { Observable } from 'rxjs';
import { TodoStore } from './todo.store';

@Component({
  selector: 'app-todo-list',
  template: `
    <button (click)="setFilter('all')">All</button>
    <button (click)="setFilter('active')">Active</button>
    <button (click)="setFilter('done')">Done</button>

    <ul>
      <li *ngFor="let todo of (visibleTodos$ | async)">
        <label>
          <input type="checkbox" [checked]="todo.done" (change)="toggle(todo.id)" />
          {{ todo.text }}
        </label>
      </li>
    </ul>

    <p>{{ remainingCount$ | async }} remaining</p>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class TodoListComponent {
  readonly visibleTodos$: Observable<{ id: string; text: string; done: boolean }[]> = this.store.visibleTodos$;
  readonly remainingCount$ = this.store.remainingCount$;

  constructor(private readonly store: TodoStore) {}

  toggle(id: string): void {
    this.store.toggleTodo(id);
  }

  setFilter(filter: 'all' | 'active' | 'done'): void {
    this.store.setFilter(filter);
  }
}
```

## When to Use This Skill

Use this skill for **Angular 14** state patterns based on RxJS and template `async` bindings.
If a request depends on Signals-specific APIs, treat it as outside Angular 14 scope.
