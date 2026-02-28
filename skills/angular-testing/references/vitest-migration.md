# Vitest Setup and Migration Guide (Angular 17)

Angular 17's CLI defaults to Jasmine/Karma. Vitest is optional and requires a custom setup.

## Jasmine/Karma vs Vitest

| Feature | Vitest | Jasmine/Karma |
|---------|--------|---------------|
| Speed | Fast ESM runner | Slower browser-based runner |
| Mocking | `vi.fn()`, `vi.spyOn()` | `jasmine.createSpy()`, `spyOn()` |
| Default Angular CLI support | Manual setup | Built in |
| CI command | `vitest --run` | `ng test --watch=false` |

## Install Vitest

```bash
npm install -D vitest jsdom @vitest/coverage-v8
```

## tsconfig.spec.json

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "types": ["vitest/globals"]
  },
  "include": ["src/**/*.spec.ts", "src/test-setup.ts"]
}
```

## vitest.config.ts

```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    include: ['src/**/*.spec.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
    },
  },
});
```

## package.json Scripts

```json
{
  "scripts": {
    "test": "ng test",
    "test:vitest": "vitest",
    "test:vitest:ci": "vitest --run --coverage"
  }
}
```

## Migration Tips

### Spies

```typescript
// Jasmine
const spy = jasmine.createSpy('callback');
spy.and.returnValue('value');

// Vitest
const spy = vi.fn().mockReturnValue('value');
```

### Timers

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

## Running Vitest

```bash
npm run test:vitest
npm run test:vitest:ci
```
