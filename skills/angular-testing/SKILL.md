---
name: angular-testing
description: Test Angular 14 applications with Jasmine, Karma, and TestBed defaults. Use for component, service, and HTTP unit tests in module-based projects.
---

# Angular 14 Testing (Jasmine + Karma + TestBed)

This skill targets **Angular 14**.
Use the default Angular 14 unit testing stack: **Jasmine + Karma + TestBed**.

## Default Angular 14 Test Target

`angular.json` should use Karma for the test builder:

```json
{
  "projects": {
    "my-app": {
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

Run tests:

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
ng test --code-coverage
```

## Component Test with TestBed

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

  it('creates the component', () => {
    expect(component).toBeTruthy();
  });

  it('increments count', () => {
    component.increment();
    expect(component.count).toBe(1);
  });

  it('renders current count', () => {
    component.count = 3;
    fixture.detectChanges();

    expect(fixture.nativeElement.textContent).toContain('3');
  });
});
```

## Service Test

```typescript
import { TestBed } from '@angular/core/testing';
import { AuthService } from './auth.service';

describe('AuthService', () => {
  let service: AuthService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(AuthService);
  });

  it('returns false before login', () => {
    expect(service.isLoggedIn()).toBeFalse();
  });
});
```

## HTTP Service Test (Angular 14 Pattern)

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
    });

    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('fetches user by id', () => {
    const mockUser = { id: '1', name: 'Ava' };

    service.getUser('1').subscribe(user => {
      expect(user).toEqual(mockUser);
    });

    const req = httpMock.expectOne('/api/users/1');
    expect(req.request.method).toBe('GET');
    req.flush(mockUser);
  });
});
```

## Testing `@Input()` and `@Output()`

```typescript
import { Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-item',
  template: `<button (click)="select()">{{ item?.name }}</button>`,
})
export class ItemComponent {
  @Input() item: { id: string; name: string } | null = null;
  @Output() selected = new EventEmitter<{ id: string; name: string }>();

  select(): void {
    if (this.item) {
      this.selected.emit(this.item);
    }
  }
}
```

```typescript
it('emits selected item on click', () => {
  const fixture = TestBed.createComponent(ItemComponent);
  const item = { id: '1', name: 'Notebook' };

  fixture.componentInstance.item = item;
  fixture.detectChanges();

  let emitted: { id: string; name: string } | undefined;
  fixture.componentInstance.selected.subscribe(value => (emitted = value));

  fixture.nativeElement.querySelector('button').click();
  expect(emitted).toEqual(item);
});
```

## Async Testing Helpers

```typescript
import { fakeAsync, tick } from '@angular/core/testing';

it('debounces search', fakeAsync(() => {
  const fixture = TestBed.createComponent(SearchComponent);
  fixture.detectChanges();

  fixture.componentInstance.query = 'angular';
  fixture.componentInstance.onQueryChange();

  tick(300);
  fixture.detectChanges();

  expect(fixture.componentInstance.results.length).toBeGreaterThan(0);
}));
```
