---
name: angular-signals
description: Implement reactive state management in Angular 9 using RxJS BehaviorSubject/Observable patterns. Use for writable state, derived streams, async pipe templates, and side effects with subscriptions.
---

# Angular Reactive State for Angular 9 (RxJS-first)

Angular 9 does not include fine-grained reactivity APIs from newer Angular releases. Use RxJS patterns to model the same ideas safely.

## Angular 9 Equivalents

| Modern API idea | Angular 9-safe alternative |
|---|---|
| writable local state | `BehaviorSubject<T>` |
| derived state | `combineLatest`, `map`, `distinctUntilChanged`, or a getter over `.value` |
| reactive side effects | `Observable` subscription + `takeUntil` cleanup |
| read-only state stream | expose `subject.asObservable()` only |

## Writable State with BehaviorSubject

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class CounterStore {
  private readonly countSubject = new BehaviorSubject<number>(0);
  readonly count$: Observable<number> = this.countSubject.asObservable();

  setCount(value: number): void {
    this.countSubject.next(value);
  }

  increment(): void {
    this.countSubject.next(this.countSubject.value + 1);
  }

  decrement(): void {
    this.countSubject.next(this.countSubject.value - 1);
  }
}
```

## Derived State Streams

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable, combineLatest } from 'rxjs';
import { distinctUntilChanged, map } from 'rxjs/operators';

interface Todo {
  id: string;
  text: string;
  done: boolean;
}

type TodoFilter = 'all' | 'active' | 'done';

@Injectable({ providedIn: 'root' })
export class TodoStore {
  private readonly todosSubject = new BehaviorSubject<Todo[]>([]);
  private readonly filterSubject = new BehaviorSubject<TodoFilter>('all');

  readonly todos$ = this.todosSubject.asObservable();
  readonly filter$ = this.filterSubject.asObservable();

  readonly filteredTodos$: Observable<Todo[]> = combineLatest([this.todos$, this.filter$]).pipe(
    map(([todos, filter]) => {
      if (filter === 'active') {
        return todos.filter(todo => !todo.done);
      }
      if (filter === 'done') {
        return todos.filter(todo => todo.done);
      }
      return todos;
    })
  );

  readonly remainingCount$: Observable<number> = this.todos$.pipe(
    map(todos => todos.filter(todo => !todo.done).length),
    distinctUntilChanged()
  );

  // Synchronous derived getter for imperative code
  get canAddTodo(): boolean {
    return this.todosSubject.value.length < 100;
  }

  setFilter(filter: TodoFilter): void {
    this.filterSubject.next(filter);
  }
}
```

## Side Effects with Subscriptions

```typescript
import { Component, OnDestroy, OnInit } from '@angular/core';
import { Subject } from 'rxjs';
import { debounceTime, takeUntil } from 'rxjs/operators';

@Component({
  selector: 'app-search',
  template: '<input type="text" (input)="onInput($any($event.target).value)" />'
})
export class SearchComponent implements OnInit, OnDestroy {
  private readonly destroy$ = new Subject<void>();
  private readonly querySubject = new Subject<string>();

  ngOnInit(): void {
    this.querySubject.pipe(
      debounceTime(300),
      takeUntil(this.destroy$)
    ).subscribe(query => {
      console.log('Search query:', query);
    });
  }

  onInput(value: string): void {
    this.querySubject.next(value);
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

## Component State with `async` pipe (Angular 9 template syntax)

```typescript
@Component({
  selector: 'app-todo-list',
  template: `
    <form (ngSubmit)="addTodo()">
      <input [(ngModel)]="newTodoText" name="newTodoText" />
      <button type="submit">Add</button>
    </form>

    <ul *ngIf="filteredTodos$ | async as todos">
      <li *ngFor="let todo of todos" [class.done]="todo.done">
        {{ todo.text }}
      </li>
    </ul>

    <p>{{ (remainingCount$ | async) || 0 }} remaining</p>
  `
})
export class TodoListComponent {
  newTodoText = '';
  filteredTodos$ = this.todoStore.filteredTodos$;
  remainingCount$ = this.todoStore.remainingCount$;

  constructor(private readonly todoStore: TodoStore) {}

  addTodo(): void {
    // Dispatch update to store service
  }
}
```

## Practical Rules

- Keep state subjects private; expose only `Observable` streams.
- Prefer template subscriptions with `async` pipe over manual `subscribe`.
- Use operators (`map`, `combineLatest`, `withLatestFrom`) for derived state.
- Use class getters only for fast synchronous derivation from `BehaviorSubject.value`.
- Always clean up manual subscriptions with `takeUntil` in components/services.

For advanced patterns, keep shared RxJS state utilities alongside this skill.





