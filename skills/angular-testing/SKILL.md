---
name: angular-testing
description: Write unit and integration tests for Angular 9 applications using Jasmine, Karma, and TestBed. Use for component/service tests, HTTP testing, and async testing patterns.
---

# Angular Testing (Angular 9)

Default Angular 9 guidance is Jasmine + Karma + TestBed.  
Use Jasmine/Karma defaults unless the project is explicitly configured for another runner.

## Run Tests

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
ng test --code-coverage
```

## Basic Component Test (TestBed + declarations)

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <p class="count">{{ count }}</p>
    <button (click)="increment()">Increment</button>
  `
})
export class CounterComponent {
  count = 0;

  increment(): void {
    this.count += 1;
  }
}
```

```typescript
import { async, ComponentFixture, TestBed } from '@angular/core/testing';

describe('CounterComponent', function () {
  let fixture: ComponentFixture<CounterComponent>;
  let component: CounterComponent;

  beforeEach(async(function () {
    TestBed.configureTestingModule({
      declarations: [CounterComponent]
    }).compileComponents();
  }));

  beforeEach(function () {
    fixture = TestBed.createComponent(CounterComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('creates component', function () {
    expect(component).toBeTruthy();
  });

  it('increments count', function () {
    component.increment();
    expect(component.count).toBe(1);
  });

  it('renders count in template', function () {
    component.count = 5;
    fixture.detectChanges();

    const element: HTMLElement = fixture.nativeElement.querySelector('.count');
    expect(element.textContent).toContain('5');
  });
});
```

## Reactive State Testing (BehaviorSubject/Observable)

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class CounterStore {
  private readonly countSubject = new BehaviorSubject<number>(0);
  readonly count$ = this.countSubject.asObservable();

  increment(): void {
    this.countSubject.next(this.countSubject.value + 1);
  }
}
```

```typescript
describe('CounterStore', function () {
  let service: CounterStore;

  beforeEach(function () {
    TestBed.configureTestingModule({});
    service = TestBed.inject(CounterStore);
  });

  it('emits updated count', function (done) {
    service.increment();

    service.count$.subscribe(function (value) {
      expect(value).toBe(1);
      done();
    });
  });
});
```

## Service with HTTP

```typescript
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';

describe('UserService', function () {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(function () {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService]
    });

    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(function () {
    httpMock.verify();
  });

  it('fetches user by id', function () {
    const mockUser = { id: '1', name: 'Test User' };

    service.getUser('1').subscribe(function (user) {
      expect(user).toEqual(mockUser);
    });

    const req = httpMock.expectOne('/api/users/1');
    expect(req.request.method).toBe('GET');
    req.flush(mockUser);
  });
});
```

## Mocking Dependencies (Jasmine Spies)

```typescript
describe('UserProfileComponent', function () {
  let userServiceSpy: jasmine.SpyObj<UserService>;

  beforeEach(async(function () {
    userServiceSpy = jasmine.createSpyObj('UserService', ['getUser', 'updateUser']);
    userServiceSpy.getUser.and.returnValue(of({ id: '1', name: 'Test' }));

    TestBed.configureTestingModule({
      declarations: [UserProfileComponent],
      providers: [{ provide: UserService, useValue: userServiceSpy }]
    }).compileComponents();
  }));

  it('calls getUser on init', function () {
    const fixture = TestBed.createComponent(UserProfileComponent);
    fixture.detectChanges();

    expect(userServiceSpy.getUser).toHaveBeenCalledWith('1');
  });
});
```

## Testing `@Input()` and `@Output()`

```typescript
@Component({
  selector: 'app-item',
  template: '<button (click)="select()">{{ item.name }}</button>'
})
export class ItemComponent {
  @Input() item: Item;
  @Output() selected = new EventEmitter<Item>();

  select(): void {
    this.selected.emit(this.item);
  }
}
```

```typescript
describe('ItemComponent', function () {
  it('emits selected event on click', function () {
    const fixture = TestBed.createComponent(ItemComponent);
    const component = fixture.componentInstance;
    const item = { id: '1', name: 'Test Item' };

    component.item = item;
    fixture.detectChanges();

    let emitted: Item | undefined;
    component.selected.subscribe(function (value) { emitted = value; });

    fixture.nativeElement.querySelector('button').click();
    expect(emitted).toEqual(item);
  });
});
```

## Async Testing Patterns

```typescript
import { fakeAsync, flush, tick } from '@angular/core/testing';

it('debounces search', fakeAsync(function () {
  const fixture = TestBed.createComponent(SearchComponent);
  fixture.detectChanges();

  fixture.componentInstance.onQueryChanged('angular');
  tick(300);
  fixture.detectChanges();

  expect(fixture.componentInstance.results.length).toBeGreaterThan(0);
  flush();
}));
```

Use `async` for promise-based flows and `fakeAsync/tick` for timers/debounce.

For advanced testing patterns (router/forms/directives), see [references/testing-patterns.md](references/testing-patterns.md).





