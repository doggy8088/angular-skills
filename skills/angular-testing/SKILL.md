---
name: angular-testing
description: Write unit and integration tests for Angular 13 applications using Jasmine + Karma with Angular CLI and TestBed in NgModule-based projects. Use for component/service/http tests and mocking dependencies in Angular 13. Don't use for E2E testing with Cypress or Playwright, or Vitest-focused setups.
---

# Angular Testing (Angular 13)

Use this skill for Angular 13 projects. The default and recommended unit-test stack in Angular 13 is **Jasmine + Karma** through the Angular CLI.

## Angular 13 default testing stack

- Runner: `ng test`
- Builder: `@angular-devkit/build-angular:karma`
- Framework: Jasmine
- Browser launcher: Karma (`Chrome` / `ChromeHeadless`)
- Test integration point: `TestBed` with NgModule-style configuration (`declarations`, `imports`, `providers`)

`angular.json` test target (Angular 13 default):

```json
{
  "projects": {
    "your-app": {
      "architect": {
        "test": {
          "builder": "@angular-devkit/build-angular:karma",
          "options": {
            "main": "src/test.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "tsconfig.spec.json",
            "karmaConfig": "karma.conf.js"
          }
        }
      }
    }
  }
}
```

## Angular 13-safe test commands

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
ng test --code-coverage
```

## TestBed patterns for Angular 13

In Angular 13, prefer NgModule-style TestBed setup.

### Component test (NgModule declarations)

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CounterComponent } from './counter.component';

describe('CounterComponent', () => {
  let fixture: ComponentFixture<CounterComponent>;
  let component: CounterComponent;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [CounterComponent],
    }).compileComponents();

    fixture = TestBed.createComponent(CounterComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
```

### Service test with Jasmine spies

```typescript
import { TestBed } from '@angular/core/testing';
import { UserFacade } from './user-facade.service';
import { UserApi } from './user-api.service';
import { of } from 'rxjs';

describe('UserFacade', () => {
  let service: UserFacade;
  let apiSpy: jasmine.SpyObj<UserApi>;

  beforeEach(() => {
    apiSpy = jasmine.createSpyObj('UserApi', ['loadUser']);
    apiSpy.loadUser.and.returnValue(of({ id: 1, name: 'Ada' }));

    TestBed.configureTestingModule({
      providers: [
        UserFacade,
        { provide: UserApi, useValue: apiSpy },
      ],
    });

    service = TestBed.inject(UserFacade);
  });

  it('loads a user through the API service', () => {
    service.load(1).subscribe(user => {
      expect(user.name).toBe('Ada');
    });
    expect(apiSpy.loadUser).toHaveBeenCalledWith(1);
  });
});
```

### HTTP testing with HttpClientTestingModule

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
      providers: [UserService],
    });

    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => httpMock.verify());

  it('fetches a user by id', () => {
    service.getUser(1).subscribe(user => {
      expect(user.name).toBe('Test User');
    });

    const req = httpMock.expectOne('/api/users/1');
    expect(req.request.method).toBe('GET');
    req.flush({ id: 1, name: 'Test User' });
  });
});
```

### Async utilities

```typescript
import { fakeAsync, tick } from '@angular/core/testing';

it('debounces search input', fakeAsync(() => {
  component.search('angular');
  tick(300);
  expect(component.results.length).toBeGreaterThan(0);
}));
```

## Do not use in Angular 13

Avoid v20+ assumptions and APIs in Angular 13 projects:

- `@angular/build:unit-test` or Vitest-first test setup guidance
- Standalone-only TestBed patterns (`imports: [MyStandaloneComponent]` as the primary default)
- Signals APIs (`signal`, `computed`, `input()`, `output()`) in core examples
- New control flow syntax in templates (`@if`, `@for`)
- `provideHttpClient()` / `provideHttpClientTesting()`-style examples as the default path for Angular 13

Use Jasmine + Karma + TestBed NgModule patterns instead.
