---
name: angular-testing
description: Write unit and integration tests for Angular 10 using Jasmine, Karma, and TestBed.
---

# Angular Testing (Angular 10)

Use Jasmine + Karma + TestBed as the default Angular 10 testing stack.

## Run Tests

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
ng test --code-coverage
```

## Component Test

```typescript
describe('CounterComponent', () => {
  let fixture: ComponentFixture<CounterComponent>;
  let component: CounterComponent;

  beforeEach(async(() => {
    TestBed.configureTestingModule({
      declarations: [CounterComponent]
    }).compileComponents();
  }));

  beforeEach(() => {
    fixture = TestBed.createComponent(CounterComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('increments count', () => {
    component.increment();
    expect(component.count).toBe(1);
  });
});
```

## Service Test

```typescript
describe('AuthService', () => {
  let service: AuthService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(AuthService);
  });

  it('returns false by default', () => {
    expect(service.isAuthenticated()).toBe(false);
  });
});
```

## HTTP Test

```typescript
describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule]
    });
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('loads users', () => {
    service.getUsers().subscribe(users => {
      expect(users.length).toBe(1);
    });

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush([{ id: '1', name: 'Alice' }]);
  });
});
```

## Async Testing

```typescript
it('debounces search', fakeAsync(() => {
  component.query = 'angular';
  component.onQueryChange();

  tick(300);
  fixture.detectChanges();

  expect(component.results.length).toBeGreaterThan(0);
}));
```
