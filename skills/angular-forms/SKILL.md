---
name: angular-forms
description: Build forms in Angular v17 using Reactive Forms with typed controls, validation, and predictable submission flows. Use for login/profile forms, dynamic FormArray data, custom validators, and form-driven UX. Triggers on form implementation, validation, submission, or migrating ad-hoc state to Angular forms.
---

# Angular Forms

Use **Reactive Forms** in Angular 17 for production forms. They are stable, typed, and work well with signals and native control flow.

## Basic Reactive Form

```typescript
import { Component, inject, signal } from '@angular/core';
import { ReactiveFormsModule, FormBuilder, Validators } from '@angular/forms';

@Component({
  standalone: true,
  selector: 'app-login-form',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <label>
        Email
        <input type="email" formControlName="email" />
      </label>
      @if (form.controls.email.touched && form.controls.email.invalid) {
        <p class="error">Enter a valid email.</p>
      }

      <label>
        Password
        <input type="password" formControlName="password" />
      </label>
      @if (form.controls.password.touched && form.controls.password.invalid) {
        <p class="error">Password is required (min 8 chars).</p>
      }

      <button type="submit" [disabled]="form.invalid || submitting()">Sign in</button>
    </form>
  `,
})
export class LoginForm {
  private fb = inject(FormBuilder);

  form = this.fb.nonNullable.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  submitting = signal(false);

  submit() {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    this.submitting.set(true);
    const credentials = this.form.getRawValue();
    console.log('Submitting', credentials);
  }
}
```

## Dynamic Fields with FormArray

```typescript
import { FormArray } from '@angular/forms';

profileForm = this.fb.nonNullable.group({
  name: ['', Validators.required],
  skills: this.fb.array([this.fb.control('', Validators.required)]),
});

get skills(): FormArray {
  return this.profileForm.controls.skills;
}

addSkill() {
  this.skills.push(this.fb.control('', Validators.required));
}

removeSkill(index: number) {
  this.skills.removeAt(index);
}
```

## Integrating Forms with Signals

```typescript
import { computed } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { map, startWith } from 'rxjs/operators';

formValue = toSignal(
  this.form.valueChanges.pipe(startWith(this.form.getRawValue())),
  { initialValue: this.form.getRawValue() }
);

isValid = toSignal(
  this.form.statusChanges.pipe(
    map(status => status === 'VALID'),
    startWith(this.form.valid)
  ),
  { initialValue: this.form.valid }
);

submitEnabled = computed(() => this.isValid() && !this.submitting());
```

## Validation Guidance

- Use built-in validators for common rules (`required`, `email`, `minLength`, etc.)
- Add custom validators for domain rules
- Call `markAllAsTouched()` before showing submit errors
- Keep cross-field validation at group level

## References

- Advanced Reactive Forms patterns: [references/form-patterns.md](references/form-patterns.md)
- Custom controls with `ControlValueAccessor`: [references/formvalueControl-patterns.md](references/formvalueControl-patterns.md)
