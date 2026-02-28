---
name: angular-testing
description: Write unit and integration tests for Angular 12 applications using Jasmine, Karma, and TestBed. Use for component, service, and HttpClient testing with Angular 12 patterns.
---

# Angular Testing (Angular 12)

Test Angular 12 applications with Jasmine + Karma and the Angular TestBed.

## Compatibility Guardrails

- Target runtime: **Angular 12.x**
- Default runner: **Karma**
- Default assertion/mocking stack: **Jasmine**
- Keep tests NgModule-based (no standalone-only assumptions).

## Run Tests

```bash
ng test
ng test --watch=false --browsers=ChromeHeadless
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
      declarations: [CounterComponent],
    }).compileComponents();

    fixture = TestBed.createComponent(CounterComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('increments count', () => {
    component.increment();
    expect(component.count).toBe(1);
  });
});
```

## Testing Inputs and Outputs

```typescript
@Component({
  selector: 'app-item',
  template: `<button (click)="select()">{{ item?.name }}</button>`,
})
export class ItemComponent {
  @Input() item: Item | null = null;
  @Output() selected = new EventEmitter<Item>();

  select(): void {
    if (this.item) {
      this.selected.emit(this.item);
    }
  }
}
```

```typescript
it('emits selected event', () => {
  const fixture = TestBed.createComponent(ItemComponent);
  const component = fixture.componentInstance;
  const item: Item = { id: '1', name: 'Test' };

  component.item = item;
  spyOn(component.selected, 'emit');

  fixture.detectChanges();
  fixture.nativeElement.querySelector('button').click();

  expect(component.selected.emit).toHaveBeenCalledWith(item);
});
```

## Testing Services

```typescript
describe('CounterService', () => {
  let service: CounterService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(CounterService);
  });

  it('increments value', () => {
    service.increment();
    expect(service.count).toBe(1);
  });
});
```

## Service + HTTP Testing

```typescript
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';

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

  it('fetches user by id', () => {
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

## Async Test Utilities

### fakeAsync + tick

```typescript
import { fakeAsync, tick } from '@angular/core/testing';

it('debounces search input', fakeAsync(() => {
  component.search('angular');
  tick(300);
  expect(component.lastQuery).toBe('angular');
}));
```

### waitForAsync

```typescript
import { waitForAsync } from '@angular/core/testing';

it('loads data on init', waitForAsync(() => {
  fixture.detectChanges();
  fixture.whenStable().then(() => {
    expect(component.dataLoaded).toBe(true);
  });
}));
```

## Mocking Dependencies

Use Jasmine spies for dependency isolation:

```typescript
const authServiceSpy = jasmine.createSpyObj('AuthService', ['login', 'logout']);
authServiceSpy.login.and.returnValue(of({ id: '1', name: 'Test User' }));

TestBed.configureTestingModule({
  providers: [{ provide: AuthService, useValue: authServiceSpy }],
});
```

For Angular 12, keep tests Jasmine/Karma-first and Observable-first.
