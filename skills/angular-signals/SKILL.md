---
name: angular-signals
description: Implement signal-based reactive state management in Angular v17 with signal(), computed(), effect(), and RxJS interop. Use for local state, derived values, and bridging observables into signal-driven templates.
---

# Angular Signals

Signals are Angular's core reactive primitive for synchronous, fine-grained state updates.

## Core APIs

### `signal()` - Writable state

```typescript
import { signal } from '@angular/core';

const count = signal(0);
count.set(5);
count.update(value => value + 1);
```

### `computed()` - Derived values

```typescript
import { signal, computed } from '@angular/core';

const price = signal(100);
const quantity = signal(2);
const total = computed(() => price() * quantity());
```

### `effect()` - Side effects

```typescript
import { effect, signal } from '@angular/core';

const query = signal('');

effect(() => {
  console.log('Search query changed:', query());
});
```

## Component State Pattern

```typescript
import { ChangeDetectionStrategy, Component, computed, signal } from '@angular/core';

interface Todo {
  id: number;
  text: string;
  done: boolean;
}

@Component({
  standalone: true,
  selector: 'app-todo-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <input [value]="newTodo()" (input)="newTodo.set($any($event.target).value)" />
    <button (click)="addTodo()" [disabled]="!canAdd()">Add</button>

    <ul>
      @for (todo of filteredTodos(); track todo.id) {
        <li [class.done]="todo.done" (click)="toggle(todo.id)">{{ todo.text }}</li>
      }
    </ul>
  `,
})
export class TodoList {
  todos = signal<Todo[]>([]);
  filter = signal('all');
  newTodo = signal('');

  filteredTodos = computed(() => {
    const f = this.filter();
    if (f === 'active') return this.todos().filter(t => !t.done);
    if (f === 'done') return this.todos().filter(t => t.done);
    return this.todos();
  });

  canAdd = computed(() => this.newTodo().trim().length > 0);

  addTodo() {
    if (!this.canAdd()) return;

    this.todos.update(list => [
      ...list,
      { id: Date.now(), text: this.newTodo().trim(), done: false },
    ]);
    this.newTodo.set('');
  }

  toggle(id: number) {
    this.todos.update(list =>
      list.map(todo => (todo.id === id ? { ...todo, done: !todo.done } : todo))
    );
  }
}
```

## RxJS Interop

```typescript
import { toObservable, toSignal } from '@angular/core/rxjs-interop';
import { debounceTime, distinctUntilChanged, switchMap } from 'rxjs/operators';

searchTerm = signal('');

results = toSignal(
  toObservable(this.searchTerm).pipe(
    debounceTime(250),
    distinctUntilChanged(),
    switchMap(term => this.api.search(term))
  ),
  { initialValue: [] as SearchResult[] }
);
```

## Guidance

- Keep writable state private when possible; expose computed selectors
- Prefer computed for derivation over manual synchronization
- Use `effect()` for external side effects only (logging, storage, analytics)
- Convert observables at the component edge with `toSignal()`

For advanced patterns, see [references/signal-patterns.md](references/signal-patterns.md).
