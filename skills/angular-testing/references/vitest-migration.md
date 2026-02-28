# Optional Vitest Migration Guide (Angular 19 Baseline)

## Baseline and Version Caveats

- **Angular 19 default path:** Jasmine/Karma + TestBed (`@angular-devkit/build-angular:karma`).
- **Vitest in Angular 19:** optional migration/custom setup, not the default CLI baseline.
- **Angular 20+:** native Vitest builder support via `@angular/build:unit-test`.

Use this guide only when a project explicitly decides to migrate away from Jasmine/Karma.

## Vitest vs Jasmine/Karma

| Feature | Jasmine/Karma (Angular 19 baseline) | Vitest (optional migration) |
|---------|--------------------------------------|------------------------------|
| Default in Angular 19 CLI | Yes | No |
| Speed | Slower rebuilds | Faster (native ESM) |
| Mocking | `jasmine.createSpy()` | `vi.fn()`, `vi.mock()` |
| Assertions | Jasmine `expect()` | Vitest `expect()` |
| Browser runner | Karma | JSDOM/browser mode options |
| Native Angular builder | Angular 19 default | Angular 20+ (`@angular/build:unit-test`) |

## Migration from Jasmine to Vitest

### Spy Migration

```typescript
// Jasmine
const spy = jasmine.createSpy('callback');
spy.and.returnValue('value');
expect(spy).toHaveBeenCalledWith('arg');

// Vitest
const spy = vi.fn();
spy.mockReturnValue('value');
expect(spy).toHaveBeenCalledWith('arg');
```

### spyOn Migration

```typescript
// Jasmine
spyOn(service, 'method').and.returnValue(of(data));

// Vitest
vi.spyOn(service, 'method').mockReturnValue(of(data));
```

### createSpyObj Migration

```typescript
// Jasmine
const mockService = jasmine.createSpyObj('UserService', ['getUser', 'updateUser']);
mockService.getUser.and.returnValue(of({ id: '1', name: 'Test' }));

// Vitest
const mockService = {
  getUser: vi.fn(),
  updateUser: vi.fn(),
};
mockService.getUser.mockReturnValue(of({ id: '1', name: 'Test' }));
```

### Async Testing Migration

```typescript
// Jasmine
it('should load data', async () => {
  const data = await firstValueFrom(service.loadData());
  expect(data).toBeDefined();
});

// Vitest
it('should load data', async () => {
  const data = await firstValueFrom(service.loadData());
  expect(data).toBeDefined();
});
```

### Timer Migration

```typescript
// Jasmine
jasmine.clock().install();
jasmine.clock().tick(1000);
jasmine.clock().uninstall();

// Vitest
vi.useFakeTimers();
vi.advanceTimersByTime(1000);
vi.useRealTimers();
```

## Configuration Notes

### Angular 19 (default Jasmine/Karma)

Keep `angular.json` on the Karma builder unless your team has explicitly adopted Vitest.

### Angular 20+ native Vitest builder

Use this only on Angular 20+:

```json
{
  "projects": {
    "your-app": {
      "architect": {
        "test": {
          "builder": "@angular/build:unit-test",
          "options": {
            "tsConfig": "tsconfig.spec.json",
            "buildTarget": "your-app:build"
          }
        }
      }
    }
  }
}
```

### tsconfig.spec.json (Vitest projects)

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "types": ["vitest/globals"]
  },
  "include": ["src/**/*.spec.ts"]
}
```

### Optional vite.config.ts

```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    include: ['src/**/*.spec.ts'],
  },
});
```

## Running Tests After Migration

```bash
ng test
ng test --watch
ng test --code-coverage
ng test --watch=false
```
