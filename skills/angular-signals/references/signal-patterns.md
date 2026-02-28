# Angular Signal Patterns

## Table of Contents
- [Signal Store Pattern](#signal-store-pattern)
- [Async Data with toSignal](#async-data-with-tosignal)
- [Form View-Model Pattern](#form-view-model-pattern)
- [Testing Signals](#testing-signals)

## Signal Store Pattern

Use a store service when state has multiple actions and selectors.

```typescript
interface ProductState {
  products: Product[];
  selectedId: string | null;
  loading: boolean;
  error: string | null;
}

@Injectable({ providedIn: 'root' })
export class ProductStore {
  private http = inject(HttpClient);

  private state = signal<ProductState>({
    products: [],
    selectedId: null,
    loading: false,
    error: null,
  });

  readonly products = computed(() => this.state().products);
  readonly selectedId = computed(() => this.state().selectedId);
  readonly selectedProduct = computed(() =>
    this.state().products.find(p => p.id === this.state().selectedId) ?? null
  );
  readonly loading = computed(() => this.state().loading);

  select(id: string | null) {
    this.state.update(s => ({ ...s, selectedId: id }));
  }

  load() {
    this.state.update(s => ({ ...s, loading: true, error: null }));

    this.http.get<Product[]>('/api/products').subscribe({
      next: products =>
        this.state.update(s => ({ ...s, products, loading: false })),
      error: () =>
        this.state.update(s => ({ ...s, error: 'Failed to load', loading: false })),
    });
  }
}
```

## Async Data with toSignal

```typescript
@Component({
  standalone: true,
  selector: 'app-search',
  template: `
    <input [value]="query()" (input)="query.set($any($event.target).value)" />

    @if (results().length === 0) {
      <p>No results</p>
    } @else {
      <ul>
        @for (item of results(); track item.id) {
          <li>{{ item.name }}</li>
        }
      </ul>
    }
  `,
})
export class SearchComponent {
  private api = inject(SearchApi);

  query = signal('');

  results = toSignal(
    toObservable(this.query).pipe(
      debounceTime(200),
      distinctUntilChanged(),
      switchMap(q => this.api.search(q))
    ),
    { initialValue: [] as SearchResult[] }
  );
}
```

## Form View-Model Pattern

Keep temporary form state as signals, then persist via a service.

```typescript
name = signal('');
email = signal('');
submitting = signal(false);

canSubmit = computed(() =>
  this.name().trim().length > 0 && this.email().includes('@') && !this.submitting()
);

save() {
  if (!this.canSubmit()) return;

  this.submitting.set(true);
  this.profileApi.update({ name: this.name(), email: this.email() }).subscribe({
    complete: () => this.submitting.set(false),
  });
}
```

## Testing Signals

```typescript
describe('counter signals', () => {
  it('recomputes derived state', () => {
    const count = signal(1);
    const doubled = computed(() => count() * 2);

    expect(doubled()).toBe(2);
    count.set(5);
    expect(doubled()).toBe(10);
  });
});
```
