---
name: angular-testing
description: Write unit and integration tests for Angular 15 applications using Jasmine, Karma, and TestBed. Use for testing components, services, and HTTP interactions with Angular CLI defaults. Triggers on test creation, dependency mocking, or setting up unit test infrastructure. Don't use for E2E testing with Cypress or Playwright, or for testing non-Angular JavaScript/TypeScript code.
---

# Angular Testing

Test Angular 15 applications with the default Jasmine + Karma + TestBed stack.

## Default Unit Test Setup (Angular 15)

Angular 15 CLI projects use Karma for unit tests:

```json
{
  "projects": {
    "your-app": {
      "architect": {
        "test": {
          "builder": "@angular-devkit/build-angular:karma",
          "options": {
            "main": "src/test.ts",
            "polyfills": ["zone.js", "zone.js/testing"],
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
ng test                     # Run tests in watch mode
ng test --watch=false       # Single run (CI)
ng test --code-coverage     # With coverage
```

## Basic Component Test

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CounterComponent } from './counter.component';

describe('CounterComponent', () => {
  let component: CounterComponent;
  let fixture: ComponentFixture<CounterComponent>;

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

  it('should increment count', () => {
    expect(component.count).toBe(0);
    component.increment();
    expect(component.count).toBe(1);
  });

  it('should display count in template', () => {
    component.count = 5;
    fixture.detectChanges();

    const element = fixture.nativeElement.querySelector('.count');
    expect(element.textContent).toContain('5');
  });
});
```

## Testing OnPush Components

OnPush components still require explicit change detection in tests:

```typescript
import { ChangeDetectionStrategy, Component, Input } from '@angular/core';
import { TestBed } from '@angular/core/testing';

@Component({
  selector: 'app-on-push',
  template: `<span>{{ data?.name }}</span>`,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class OnPushComponent {
  @Input() data?: { name: string };
}

describe('OnPushComponent', () => {
  it('should update view when input changes', () => {
    const fixture = TestBed.configureTestingModule({
      declarations: [OnPushComponent],
    }).createComponent(OnPushComponent);

    fixture.componentInstance.data = { name: 'Initial' };
    fixture.detectChanges();
    expect(fixture.nativeElement.textContent).toContain('Initial');

    fixture.componentInstance.data = { name: 'Updated' };
    fixture.detectChanges();
    expect(fixture.nativeElement.textContent).toContain('Updated');
  });
});
```

## Testing Services

### Basic Service Test

```typescript
import { TestBed } from '@angular/core/testing';
import { CounterService } from './counter.service';

describe('CounterService', () => {
  let service: CounterService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(CounterService);
  });

  it('should increment count', () => {
    expect(service.getCount()).toBe(0);
    service.increment();
    expect(service.getCount()).toBe(1);
  });
});
```

### Service with HTTP

```typescript
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';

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

  afterEach(() => {
    httpMock.verify();
  });

  it('should fetch user by id', () => {
    const mockUser = { id: '1', name: 'Test User' };

    service.getUser('1').subscribe((user) => {
      expect(user).toEqual(mockUser);
    });

    const req = httpMock.expectOne('/api/users/1');
    expect(req.request.method).toBe('GET');
    req.flush(mockUser);
  });
});
```

## Mocking Dependencies

```typescript
describe('UserProfileComponent', () => {
  let fixture: ComponentFixture<UserProfileComponent>;
  let userServiceSpy: jasmine.SpyObj<UserService>;

  beforeEach(async () => {
    userServiceSpy = jasmine.createSpyObj('UserService', ['getUser', 'updateUser']);
    userServiceSpy.getUser.and.returnValue(of({ id: '1', name: 'Test' }));

    await TestBed.configureTestingModule({
      declarations: [UserProfileComponent],
      providers: [{ provide: UserService, useValue: userServiceSpy }],
    }).compileComponents();

    fixture = TestBed.createComponent(UserProfileComponent);
  });

  it('should call getUser on init', () => {
    fixture.detectChanges();
    expect(userServiceSpy.getUser).toHaveBeenCalledWith('1');
  });
});
```

## Testing Inputs and Outputs

```typescript
import { Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-item',
  template: `<div (click)="select()">{{ item?.name }}</div>`,
})
export class ItemComponent {
  @Input() item?: Item;
  @Output() selected = new EventEmitter<Item>();

  select(): void {
    if (this.item) {
      this.selected.emit(this.item);
    }
  }
}

describe('ItemComponent', () => {
  it('should emit selected event on click', () => {
    const fixture = TestBed.configureTestingModule({
      declarations: [ItemComponent],
    }).createComponent(ItemComponent);

    const item: Item = { id: '1', name: 'Test Item' };
    fixture.componentInstance.item = item;
    fixture.detectChanges();

    spyOn(fixture.componentInstance.selected, 'emit');
    fixture.nativeElement.querySelector('div').click();

    expect(fixture.componentInstance.selected.emit).toHaveBeenCalledWith(item);
  });
});
```

## Testing Async Operations

### Using fakeAsync

```typescript
import { fakeAsync, flush, tick } from '@angular/core/testing';

it('should debounce search', fakeAsync(() => {
  const fixture = TestBed.createComponent(SearchComponent);
  fixture.detectChanges();

  fixture.componentInstance.query = 'test';
  fixture.componentInstance.search();

  tick(300);
  fixture.detectChanges();

  expect(fixture.componentInstance.results.length).toBeGreaterThan(0);
  flush();
}));
```

### Using waitForAsync

```typescript
import { waitForAsync } from '@angular/core/testing';

it('should load data', waitForAsync(() => {
  const fixture = TestBed.createComponent(DataComponent);
  fixture.detectChanges();

  fixture.whenStable().then(() => {
    fixture.detectChanges();
    expect(fixture.componentInstance.data).toBeDefined();
  });
}));
```

For advanced testing patterns including component harnesses, router testing, form testing, and directive testing, see [references/testing-patterns.md](references/testing-patterns.md).
