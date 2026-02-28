---
name: angular-testing
description: Write unit and integration tests for Angular 11 applications using Jasmine, Karma, TestBed, and HttpClientTestingModule. Use for component and service tests, dependency mocking, and HTTP testing in NgModule-based apps.
---

# Angular Testing (Angular 11)

Test Angular 11 applications with Jasmine + Karma (CLI default), TestBed, and HttpClientTestingModule.

## Test Runner and Commands

Angular 11 projects run unit tests through Karma:

```bash
ng test
ng test --watch=false
ng test --code-coverage
```

## Basic Component Test (Jasmine + TestBed)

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
  });

  beforeEach(() => {
    fixture = TestBed.createComponent(CounterComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('increments count', () => {
    expect(component.count).toBe(0);
    component.increment();
    expect(component.count).toBe(1);
  });
});
```

## Testing OnPush Components

```typescript
@Component({
  selector: 'app-on-push',
  template: `<span>{{ data.name }}</span>`,
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class OnPushComponent {
  @Input() data: { name: string };
}

it('updates template when input changes', () => {
  const fixture = TestBed.createComponent(OnPushComponent);
  fixture.componentInstance.data = { name: 'Initial' };
  fixture.detectChanges();

  expect(fixture.nativeElement.textContent).toContain('Initial');

  fixture.componentInstance.data = { name: 'Updated' };
  fixture.detectChanges();

  expect(fixture.nativeElement.textContent).toContain('Updated');
});
```

## Testing Services

```typescript
import { TestBed } from '@angular/core/testing';
import { CounterService } from './counter.service';

describe('CounterService', () => {
  let service: CounterService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(CounterService);
  });

  it('increments count', () => {
    expect(service.count).toBe(0);
    service.increment();
    expect(service.count).toBe(1);
  });
});
```

## Service with HTTP (HttpClientTestingModule)

```typescript
import { TestBed } from '@angular/core/testing';
import {
  HttpClientTestingModule,
  HttpTestingController,
} from '@angular/common/http/testing';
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

  afterEach(() => {
    httpMock.verify();
  });

  it('fetches user by id', () => {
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

## Mocking Dependencies with Jasmine Spies

```typescript
import { of } from 'rxjs';

describe('UserProfileComponent', () => {
  const userServiceSpy = jasmine.createSpyObj('UserService', ['getUser', 'updateUser']);

  beforeEach(async () => {
    userServiceSpy.getUser.and.returnValue(of({ id: '1', name: 'Test' }));

    await TestBed.configureTestingModule({
      declarations: [UserProfileComponent],
      providers: [{ provide: UserService, useValue: userServiceSpy }],
    }).compileComponents();
  });

  it('calls getUser on init', () => {
    const fixture = TestBed.createComponent(UserProfileComponent);
    fixture.detectChanges();

    expect(userServiceSpy.getUser).toHaveBeenCalledWith('1');
  });
});
```

## Testing Inputs and Outputs

```typescript
@Component({
  selector: 'app-item',
  template: `<div (click)="select()">{{ item.name }}</div>`,
})
export class ItemComponent {
  @Input() item: Item;
  @Output() selected = new EventEmitter<Item>();

  select(): void {
    this.selected.emit(this.item);
  }
}

it('emits selected item on click', () => {
  const fixture = TestBed.createComponent(ItemComponent);
  const item: Item = { id: '1', name: 'Test Item' };

  fixture.componentInstance.item = item;
  fixture.detectChanges();

  spyOn(fixture.componentInstance.selected, 'emit');
  fixture.nativeElement.querySelector('div').click();

  expect(fixture.componentInstance.selected.emit).toHaveBeenCalledWith(item);
});
```

## Testing Async Code

### fakeAsync + tick

```typescript
import { fakeAsync, tick } from '@angular/core/testing';

it('debounces search', fakeAsync(() => {
  const fixture = TestBed.createComponent(SearchComponent);
  fixture.detectChanges();

  fixture.componentInstance.query = 'angular';
  fixture.componentInstance.onQueryChanged();

  tick(300);
  fixture.detectChanges();

  expect(fixture.componentInstance.results.length).toBeGreaterThan(0);
}));
```

### waitForAsync + whenStable

```typescript
import { waitForAsync } from '@angular/core/testing';

it('loads data', waitForAsync(() => {
  const fixture = TestBed.createComponent(DataComponent);
  fixture.detectChanges();

  fixture.whenStable().then(() => {
    fixture.detectChanges();
    expect(fixture.componentInstance.data).toBeDefined();
  });
}));
```

## Angular 11 Guardrails

- Default unit test stack is Jasmine + Karma.
- Use `TestBed` with `declarations`/`imports` for NgModule-based tests.
- Use `HttpClientTestingModule` + `HttpTestingController` for HTTP tests.
- Do **not** assume Vitest, `@angular/build:unit-test`, standalone components, or signal/resource testing APIs.
