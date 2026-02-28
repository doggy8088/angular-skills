---
name: angular-signals
description: Implement reactive state management in Angular 10 using RxJS BehaviorSubject, Subject, Observable, and async pipe patterns.
---

# Angular Reactive State (Angular 10, RxJS-first)

Angular 10 does not include Signals APIs. Use RxJS-based state patterns.

## Recommended Building Blocks

- `BehaviorSubject<T>` for writable state with current value access
- `Observable<T>` for read-only streams
- `combineLatest`, `map`, `filter`, `distinctUntilChanged` for derived state
- `async` pipe in templates to avoid manual subscriptions
- `takeUntil` + `ngOnDestroy` for cleanup when you must subscribe in code

## Simple Store Service

```typescript
@Injectable({ providedIn: 'root' })
export class CounterStore {
  private readonly countSubject = new BehaviorSubject<number>(0);
  readonly count$ = this.countSubject.asObservable();

  increment(): void {
    this.countSubject.next(this.countSubject.value + 1);
  }

  reset(): void {
    this.countSubject.next(0);
  }
}
```

## Derived Streams

```typescript
interface Todo { id: string; text: string; done: boolean; }

@Injectable({ providedIn: 'root' })
export class TodoStore {
  private readonly todosSubject = new BehaviorSubject<Todo[]>([]);
  private readonly filterSubject = new BehaviorSubject<'all' | 'active' | 'done'>('all');

  readonly todos$ = this.todosSubject.asObservable();
  readonly filter$ = this.filterSubject.asObservable();

  readonly filteredTodos$ = combineLatest([this.todos$, this.filter$]).pipe(
    map(([todos, filter]) => {
      if (filter === 'active') { return todos.filter(t => !t.done); }
      if (filter === 'done') { return todos.filter(t => t.done); }
      return todos;
    })
  );

  readonly remainingCount$ = this.todos$.pipe(
    map(todos => todos.filter(t => !t.done).length),
    distinctUntilChanged()
  );
}
```

## Component Usage with async Pipe

```typescript
@Component({
  selector: 'app-todo-list',
  template: `
    <button (click)="setFilter('all')">All</button>
    <button (click)="setFilter('active')">Active</button>
    <button (click)="setFilter('done')">Done</button>

    <ul>
      <li *ngFor="let todo of (store.filteredTodos$ | async)">{{ todo.text }}</li>
    </ul>

    <p>Remaining: {{ store.remainingCount$ | async }}</p>
  `
})
export class TodoListComponent {
  constructor(public store: TodoStore) {}

  setFilter(filter: 'all' | 'active' | 'done'): void {
    this.store.setFilter(filter);
  }
}
```

## Side Effects with Cleanup

```typescript
export class SearchComponent implements OnDestroy {
  private readonly destroy$ = new Subject<void>();

  constructor(private route: ActivatedRoute, private analytics: AnalyticsService) {
    this.route.queryParamMap
      .pipe(takeUntil(this.destroy$))
      .subscribe(params => {
        this.analytics.track('query_changed', { q: params.get('q') || '' });
      });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```
