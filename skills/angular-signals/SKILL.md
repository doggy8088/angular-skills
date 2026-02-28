---
name: angular-signals
description: Implement signal-based reactive state management in Angular 16 using signal(), computed(), and effect(). Use for component/service state, derived values, and RxJS interop, with HttpClient + RxJS for async data.
---

# Angular Signals (Angular 16)

Use signals for synchronous reactive state. In Angular 16, rely on the stable core APIs:
- `signal()` for writable state
- `computed()` for derived state
- `effect()` for side effects

## signal() - Writable State

```typescript
import { signal } from '@angular/core';

const count = signal(0);

console.log(count()); // 0
count.set(5);
count.update(v => v + 1);

const user = signal<User | null>(null);
user.set({ id: 1, name: 'Alice' });
```

## computed() - Derived State

```typescript
import { signal, computed } from '@angular/core';

const firstName = signal('John');
const lastName = signal('Doe');

const fullName = computed(() => `${firstName()} ${lastName()}`);

const items = signal<Item[]>([]);
const query = signal('');

const filteredItems = computed(() => {
  const q = query().toLowerCase();
  return items().filter(i => i.name.toLowerCase().includes(q));
});

const total = computed(() =>
  filteredItems().reduce((sum, item) => sum + item.price, 0)
);
```

## effect() - Side Effects

```typescript
import { Component, effect, signal } from '@angular/core';

@Component({
  selector: 'app-search',
  standalone: true,
  template: `<input [value]="query()" (input)="query.set($any($event.target).value)" />`,
})
export class SearchComponent {
  query = signal('');

  constructor() {
    effect(() => {
      console.log('Query changed:', this.query());
    });

    effect((onCleanup) => {
      const timer = setInterval(() => {
        console.log('Current query:', this.query());
      }, 1000);

      onCleanup(() => clearInterval(timer));
    });
  }
}
```

## Component State Pattern

```typescript
import { CommonModule } from '@angular/common';
import { Component, computed, signal } from '@angular/core';

interface Todo {
  id: string;
  text: string;
  done: boolean;
}

@Component({
  selector: 'app-todo-list',
  standalone: true,
  imports: [CommonModule],
  template: `
    <input
      [value]="newTodo()"
      (input)="newTodo.set($any($event.target).value)"
      placeholder="New todo"
    />
    <button (click)="addTodo()" [disabled]="!canAdd()">Add</button>

    <ul>
      <li *ngFor="let todo of filteredTodos(); trackBy: trackById">
        <label>
          <input type="checkbox" [checked]="todo.done" (change)="toggleTodo(todo.id)" />
          <span [style.text-decoration]="todo.done ? 'line-through' : 'none'">{{ todo.text }}</span>
        </label>
      </li>
    </ul>

    <p>{{ remaining() }} remaining</p>
  `,
})
export class TodoListComponent {
  todos = signal<Todo[]>([]);
  newTodo = signal('');
  filter = signal<'all' | 'active' | 'done'>('all');

  canAdd = computed(() => this.newTodo().trim().length > 0);

  filteredTodos = computed(() => {
    const all = this.todos();
    switch (this.filter()) {
      case 'active':
        return all.filter(t => !t.done);
      case 'done':
        return all.filter(t => t.done);
      default:
        return all;
    }
  });

  remaining = computed(() => this.todos().filter(t => !t.done).length);

  addTodo(): void {
    const text = this.newTodo().trim();
    if (!text) return;

    this.todos.update(current => [
      ...current,
      { id: crypto.randomUUID(), text, done: false },
    ]);
    this.newTodo.set('');
  }

  toggleTodo(id: string): void {
    this.todos.update(current =>
      current.map(todo =>
        todo.id === id ? { ...todo, done: !todo.done } : todo
      )
    );
  }

  trackById(_index: number, todo: Todo): string {
    return todo.id;
  }
}
```

## Service State Pattern

```typescript
import { Injectable, computed, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { firstValueFrom } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class AuthStore {
  private http = inject(HttpClient);

  private _user = signal<User | null>(null);
  private _loading = signal(false);

  readonly user = this._user.asReadonly();
  readonly loading = this._loading.asReadonly();
  readonly isAuthenticated = computed(() => this._user() !== null);

  async login(credentials: Credentials): Promise<void> {
    this._loading.set(true);
    try {
      const user = await firstValueFrom(
        this.http.post<User>('/api/login', credentials)
      );
      this._user.set(user);
    } finally {
      this._loading.set(false);
    }
  }

  logout(): void {
    this._user.set(null);
  }
}
```

## RxJS Interop (Angular 16)

```typescript
import { CommonModule } from '@angular/common';
import { Component, inject, signal } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, switchMap } from 'rxjs';

@Component({
  selector: 'app-user-search',
  standalone: true,
  imports: [CommonModule],
  template: `
    <input [value]="query()" (input)="query.set($any($event.target).value)" />
    <ul>
      <li *ngFor="let user of users()">{{ user.name }}</li>
    </ul>
  `,
})
export class UserSearchComponent {
  private http = inject(HttpClient);

  query = signal('');

  users = toSignal(
    toObservable(this.query).pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(q => this.http.get<User[]>('/api/users/search', { params: { q } }))
    ),
    { initialValue: [] as User[] }
  );
}
```

## Practical Rules

- Keep source state in writable signals and derive everything else with `computed()`.
- Keep `effect()` for side effects (logging, storage sync, analytics), not state propagation.
- For API calls, use `HttpClient` + RxJS and bridge to signals only when needed for templates.
- Always update arrays/objects immutably (`set`/`update`) so reactivity stays predictable.
