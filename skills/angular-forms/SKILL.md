---
name: angular-forms
description: Build forms in Angular 19 with Reactive Forms as the default path. Use typed controls, validation, dynamic fields, and custom controls with ControlValueAccessor. Signal Forms (`@angular/forms/signals`) are Angular 21+ experimental compatibility only.
---

# Angular Forms (Angular 19 Baseline)

Use **Reactive Forms** as the primary and recommended approach for Angular 19.

## Recommended References

- [references/form-patterns.md](references/form-patterns.md) — Angular 19 Reactive Forms patterns.
- [references/formvalueControl-patterns.md](references/formvalueControl-patterns.md) — custom form controls using `ControlValueAccessor` (Angular 19 default).

## Quick Start (Reactive Forms)

```typescript
import { Component, inject } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-login',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <input type="email" formControlName="email" />
      @if (form.controls.email.touched && form.controls.email.hasError('required')) {
        <p>Email is required.</p>
      }

      <input type="password" formControlName="password" />
      @if (form.controls.password.touched && form.controls.password.hasError('minlength')) {
        <p>Password must be at least 8 characters.</p>
      }

      <button type="submit" [disabled]="form.invalid">Login</button>
    </form>
  `,
})
export class LoginComponent {
  private fb = inject(NonNullableFormBuilder);

  readonly form = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  onSubmit(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    console.log(this.form.getRawValue());
  }
}
```

## Angular 19 Guidance

- Prefer typed Reactive Forms APIs (`NonNullableFormBuilder`, `FormGroup`, `FormArray`).
- Keep validation and submission logic in component code.
- Build reusable custom controls with `ControlValueAccessor` for compatibility across Angular 19 projects.

## Compatibility Note: Signal Forms (`@angular/forms/signals`)

Signal Forms, including `FormValueControl`, are **not** the Angular 19 baseline.
Treat them as Angular 21+ experimental compatibility notes only, not default implementation guidance.
