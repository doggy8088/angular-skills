---
name: angular-testing
description: Write unit and integration tests for Angular v17 applications using TestBed with Jasmine/Karma by default, plus optional Vitest setups. Use for testing standalone components, services with inject(), signals, and HTTP interactions.
---

# Angular Testing

Test Angular 17 apps with **TestBed + Jasmine/Karma** (default CLI setup). Use Vitest only as an optional custom runner.

## Default Test Runner in Angular 17

```bash
ng test
ng test --watch
ng test --code-coverage
```

## Basic Component Test

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CounterComponent } from './counter.component';

describe('CounterComponent', () => {
  let fixture: ComponentFixture<CounterComponent>;
  let component: CounterComponent;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [CounterComponent],
    }).compileComponents();

    fixture = TestBed.createComponent(CounterComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('creates the component', () => {
    expect(component).toBeTruthy();
  });

  it('increments the count', () => {
    component.increment();
    expect(component.count()).toBe(1);
  });
});
```

## Testing Signal Logic

```typescript
import { computed, signal } from '@angular/core';

describe('signal logic', () => {
  it('updates computed values', () => {
    const count = signal(0);
    const doubled = computed(() => count() * 2);

    expect(doubled()).toBe(0);
    count.set(4);
    expect(doubled()).toBe(8);
  });
});
```

## Testing HTTP Services

```typescript
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';

describe('UserService', () => {
  let httpMock: HttpTestingController;
  let service: UserService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService],
    });

    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpMock.verify());

  it('loads users', () => {
    service.getUsers().subscribe(users => {
      expect(users.length).toBe(1);
    });

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush([{ id: '1', name: 'Ada', email: 'ada@example.com' }]);
  });
});
```

## Optional Vitest Setup

Angular 17 does **not** include a native Vitest builder. If you use Vitest, run it directly via `vitest` scripts and keep Angular compilation/test utilities configured manually.

See [references/vitest-migration.md](references/vitest-migration.md) for a practical migration guide.
