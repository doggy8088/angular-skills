---
name: angular-testing
description: Write unit and integration tests for Angular 8 applications using Jasmine, Karma, and TestBed. Use for component/service tests, dependency mocking, router tests, and HTTP tests with HttpClientTestingModule. Do not use for Cypress/Playwright E2E workflows or non-Angular JavaScript utilities.
---

# Angular Testing

Test Angular 8 applications with the default stack: **Jasmine + Karma + TestBed**.

## Angular 8 Testing Stack

Angular CLI 8 projects use Karma and Jasmine out of the box:

- `@angular-devkit/build-angular` (Karma builder)
- `karma`, `karma-jasmine`, `karma-chrome-launcher`
- `jasmine-core`, `@types/jasmine`
- `@angular/core/testing` and `TestBed`

Typical commands:

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
ng test --code-coverage
```

## Basic Component Test with TestBed

Use `declarations` for components, directives, and pipes in Angular 8 tests.

```typescript
import { async, ComponentFixture, TestBed } from '@angular/core/testing';
import { CounterComponent } from './counter.component';

describe('CounterComponent', () => {
  let component: CounterComponent;
  let fixture: ComponentFixture<CounterComponent>;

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

  it('creates the component', () => {
    expect(component).toBeTruthy();
  });

  it('increments count', () => {
    expect(component.count).toBe(0);
    component.increment();
    expect(component.count).toBe(1);
  });

  it('renders count in template', () => {
    component.count = 5;
    fixture.detectChanges();
    const element: HTMLElement = fixture.nativeElement.querySelector('.count');
    expect(element.textContent).toContain('5');
  });
});
```

## Testing Inputs and Outputs

```typescript
import { Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-item',
  template: '<button (click)="select()">{{ item.name }}</button>'
})
export class ItemComponent {
  @Input() item: { id: string; name: string };
  @Output() selected = new EventEmitter<{ id: string; name: string }>();

  select() {
    this.selected.emit(this.item);
  }
}

describe('ItemComponent', () => {
  let fixture: ComponentFixture<ItemComponent>;

  beforeEach(async(() => {
    TestBed.configureTestingModule({
      declarations: [ItemComponent]
    }).compileComponents();
  }));

  beforeEach(() => {
    fixture = TestBed.createComponent(ItemComponent);
  });

  it('emits selected event on click', () => {
    const item = { id: '1', name: 'Test Item' };
    fixture.componentInstance.item = item;
    fixture.detectChanges();

    spyOn(fixture.componentInstance.selected, 'emit');

    const button: HTMLButtonElement = fixture.nativeElement.querySelector('button');
    button.click();

    expect(fixture.componentInstance.selected.emit).toHaveBeenCalledWith(item);
  });
});
```

## Service Tests

### Pure Service Logic

```typescript
describe('CounterService', () => {
  let service: CounterService;

  beforeEach(() => {
    service = new CounterService();
  });

  it('increments and resets', () => {
    service.increment();
    expect(service.count).toBe(1);
    service.reset();
    expect(service.count).toBe(0);
  });
});
```

### Service with Dependencies

```typescript
describe('DashboardService', () => {
  let service: DashboardService;
  let authServiceSpy: jasmine.SpyObj<AuthService>;

  beforeEach(() => {
    authServiceSpy = jasmine.createSpyObj('AuthService', ['isLoggedIn']);
    authServiceSpy.isLoggedIn.and.returnValue(true);

    TestBed.configureTestingModule({
      providers: [
        DashboardService,
        { provide: AuthService, useValue: authServiceSpy }
      ]
    });

    service = TestBed.get(DashboardService);
  });

  it('returns secure widgets for logged in users', () => {
    expect(service.getWidgets().length).toBeGreaterThan(0);
    expect(authServiceSpy.isLoggedIn).toHaveBeenCalled();
  });
});
```

## HTTP Tests with HttpClientTestingModule

Use `HttpClientTestingModule` and `HttpTestingController` for deterministic HTTP tests.

```typescript
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { UserService } from './user.service';

describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService]
    });

    service = TestBed.get(UserService);
    httpMock = TestBed.get(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('fetches a user by id', () => {
    const mockUser = { id: '1', name: 'Test User' };

    service.getUser('1').subscribe(user => {
      expect(user).toEqual(mockUser);
    });

    const req = httpMock.expectOne('/api/users/1');
    expect(req.request.method).toBe('GET');
    req.flush(mockUser);
  });
});
```

## Router-Related Tests

Use `RouterTestingModule` when templates include navigation directives or route-driven behavior.

```typescript
import { Location } from '@angular/common';
import { Router } from '@angular/router';
import { RouterTestingModule } from '@angular/router/testing';

describe('Navigation integration', () => {
  let router: Router;
  let location: Location;
  let fixture: ComponentFixture<AppComponent>;

  beforeEach(async(() => {
    TestBed.configureTestingModule({
      imports: [
        RouterTestingModule.withRoutes([
          { path: 'home', component: HomeComponent },
          { path: 'users', component: UsersComponent }
        ])
      ],
      declarations: [AppComponent, HomeComponent, UsersComponent]
    }).compileComponents();
  }));

  beforeEach(() => {
    router = TestBed.get(Router);
    location = TestBed.get(Location);
    fixture = TestBed.createComponent(AppComponent);
    router.initialNavigation();
  });

  it('navigates to /users', async(() => {
    router.navigate(['/users']).then(() => {
      expect(location.path()).toBe('/users');
    });
  }));
});
```

## Async Testing Patterns in Angular 8

### `async` + `whenStable`

```typescript
import { async } from '@angular/core/testing';

it('loads data after promise resolves', async(() => {
  const fixture = TestBed.createComponent(DataComponent);
  fixture.detectChanges();

  fixture.whenStable().then(() => {
    fixture.detectChanges();
    expect(fixture.componentInstance.data).toBeDefined();
  });
}));
```

### `fakeAsync` + `tick`

```typescript
import { fakeAsync, tick } from '@angular/core/testing';

it('debounces search input', fakeAsync(() => {
  const fixture = TestBed.createComponent(SearchComponent);
  fixture.detectChanges();

  fixture.componentInstance.query = 'angular';
  fixture.componentInstance.onQueryChange();
  tick(300);
  fixture.detectChanges();

  expect(fixture.componentInstance.results.length).toBeGreaterThan(0);
}));
```

## Practical Karma/Jasmine Tips

- Keep tests isolated: create fresh fixture and state per `it`.
- Prefer `jasmine.createSpyObj` for dependency mocks.
- Use `fit` and `fdescribe` only for temporary local debugging.
- Always run one full non-watch pass before committing:

```bash
ng test --watch=false --browsers=ChromeHeadless --code-coverage
```

For deeper examples (forms, directives, and advanced fixture patterns), see [references/testing-patterns.md](references/testing-patterns.md).
