---
name: angular-signals
description: Implement reactive state management in Angular 12 using RxJS Observables and Subjects. Use for component/service state, derived streams, and side effects without signal APIs.
---

# Angular Reactive State (Angular 12)

Use RxJS as the default state model for Angular 12 projects.

## Compatibility Guardrails

- Target runtime: **Angular 12.x**
- Signal APIs from newer Angular versions are **out-of-scope** for this repo.
- Prefer `BehaviorSubject`, `ReplaySubject`, `Observable`, and `async` pipe.

## Core RxJS State APIs

### Writable State with BehaviorSubject

```typescript
private readonly countSubject = new BehaviorSubject<number>(0);
readonly count$ = this.countSubject.asObservable();

increment(): void {
  this.countSubject.next(this.countSubject.value + 1);
}

reset(): void {
  this.countSubject.next(0);
}
```

### Derived State with Operators

```typescript
readonly todos$ = this.todosSubject.asObservable();

readonly remainingCount$ = this.todos$.pipe(
  map(todos => todos.filter(todo => !todo.done).length),
  distinctUntilChanged(),
  shareReplay(1)
);

readonly hasTodos$ = this.todos$.pipe(
  map(todos => todos.length > 0),
  distinctUntilChanged()
);
```

### Side Effects with Stream Pipelines

```typescript
readonly results$ = this.queryControl.valueChanges.pipe(
  startWith(''),
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(query => this.http.get<Result[]>('/api/search', { params: { q: query || '' } })),
  catchError(() => of([])),
  shareReplay(1)
);
```

## Component State Pattern

```typescript
@Component({
  selector: 'app-todo-list',
  template: `
    <input [formControl]="queryControl" placeholder="Filter todos" />
    <button (click)="addTodo()">Add</button>

    <ul>
      <li *ngFor="let todo of filteredTodos$ | async">
        <label>
          <input type="checkbox" [checked]="todo.done" (change)="toggleTodo(todo.id)" />
          {{ todo.text }}
        </label>
      </li>
    </ul>

    <p>{{ remainingCount$ | async }} remaining</p>
  `,
})
export class TodoListComponent {
  queryControl = new FormControl('');
  private readonly todosSubject = new BehaviorSubject<Todo[]>([]);
  readonly todos$ = this.todosSubject.asObservable();

  readonly filteredTodos$ = combineLatest([
    this.todos$,
    this.queryControl.valueChanges.pipe(startWith('')),
  ]).pipe(
    map(([todos, query]) =>
      todos.filter(todo => todo.text.toLowerCase().includes((query || '').toLowerCase()))
    ),
    shareReplay(1)
  );

  readonly remainingCount$ = this.todos$.pipe(
    map(todos => todos.filter(todo => !todo.done).length)
  );

  addTodo(): void {
    const nextTodo: Todo = { id: Date.now().toString(), text: 'New task', done: false };
    this.todosSubject.next([...this.todosSubject.value, nextTodo]);
  }

  toggleTodo(id: string): void {
    this.todosSubject.next(
      this.todosSubject.value.map(todo =>
        todo.id === id ? { ...todo, done: !todo.done } : todo
      )
    );
  }
}
```

## Service State Pattern

```typescript
@Injectable({ providedIn: 'root' })
export class AuthStateService {
  private readonly userSubject = new BehaviorSubject<User | null>(null);
  private readonly loadingSubject = new BehaviorSubject<boolean>(false);

  readonly user$ = this.userSubject.asObservable();
  readonly loading$ = this.loadingSubject.asObservable();
  readonly isAuthenticated$ = this.user$.pipe(
    map(user => !!user),
    distinctUntilChanged()
  );

  constructor(private http: HttpClient) {}

  login(credentials: Credentials): Observable<User> {
    this.loadingSubject.next(true);

    return this.http.post<User>('/api/login', credentials).pipe(
      tap(user => this.userSubject.next(user)),
      finalize(() => this.loadingSubject.next(false))
    );
  }

  logout(): void {
    this.userSubject.next(null);
  }
}
```

## Store-Like State Shape

```typescript
interface ViewState<T> {
  data: T;
  loading: boolean;
  error: string | null;
}

private readonly initialState: ViewState<User[]> = {
  data: [],
  loading: false,
  error: null,
};

private readonly stateSubject = new BehaviorSubject<ViewState<User[]>>(this.initialState);
readonly state$ = this.stateSubject.asObservable();
readonly users$ = this.state$.pipe(map(state => state.data));
readonly loading$ = this.state$.pipe(map(state => state.loading));
readonly error$ = this.state$.pipe(map(state => state.error));
```

For Angular 12, keep state flows Observable-first and template bindings `async`-pipe-first.
