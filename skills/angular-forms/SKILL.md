---
name: angular-forms
description: Build forms in Angular 18 with Reactive Forms as the default approach. Use for typed form models, validation, form state handling, dynamic FormArray fields, and submission/error workflows.
---

# Angular Forms (Angular 18 Baseline)

Use **Reactive Forms** as the primary/default form approach in Angular 18.

## Basic Setup

```typescript
import { Component, inject } from '@angular/core';
import {
  NonNullableFormBuilder,
  ReactiveFormsModule,
  Validators,
} from '@angular/forms';

@Component({
  selector: 'app-login',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <label>
        Email
        <input type="email" formControlName="email" />
      </label>
      @if (form.controls.email.touched && form.controls.email.errors?.['required']) {
        <p class="error">Email is required</p>
      }
      @if (form.controls.email.touched && form.controls.email.errors?.['email']) {
        <p class="error">Enter a valid email</p>
      }

      <label>
        Password
        <input type="password" formControlName="password" />
      </label>
      @if (form.controls.password.touched && form.controls.password.errors?.['required']) {
        <p class="error">Password is required</p>
      }

      <button type="submit" [disabled]="form.invalid">Login</button>
    </form>
  `,
})
export class Login {
  private fb = inject(NonNullableFormBuilder);

  form = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  onSubmit() {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    const credentials = this.form.getRawValue();
    console.log('Submitting:', credentials);
  }
}
```

## Form Models

Reactive Forms use `FormGroup`, `FormControl`, and `FormArray` as the source of truth.

```typescript
import { FormControl, FormGroup } from '@angular/forms';

interface UserProfileForm {
  name: FormControl<string>;
  email: FormControl<string>;
  age: FormControl<number | null>;
  preferences: FormGroup<{
    newsletter: FormControl<boolean>;
    theme: FormControl<'light' | 'dark'>;
  }>;
}

const userForm = new FormGroup<UserProfileForm>({
  name: new FormControl('', { nonNullable: true }),
  email: new FormControl('', { nonNullable: true }),
  age: new FormControl<number | null>(null),
  preferences: new FormGroup({
    newsletter: new FormControl(false, { nonNullable: true }),
    theme: new FormControl<'light' | 'dark'>('light', { nonNullable: true }),
  }),
});
```

### Reading Values

```typescript
// Strongly typed value object
const value = this.form.value;

// Includes disabled controls too
const rawValue = this.form.getRawValue();

// Single control
const email = this.form.controls.email.value;
```

### Updating Values

```typescript
// Update all controls
this.form.setValue({
  email: 'alice@example.com',
  password: 'super-secret',
});

// Partial update
this.form.patchValue({
  email: 'bob@example.com',
});

// Single control
this.form.controls.password.setValue('new-password');
```

## Field State

```typescript
const email = this.form.controls.email;

email.valid;      // true when valid
email.invalid;    // true when invalid
email.errors;     // validation errors map or null
email.pending;    // async validators running

email.touched;    // focused + blurred
email.dirty;      // changed by user
email.pristine;   // untouched since init/reset

email.disabled;   // disabled from validation/value
```

### Form-Level State

```typescript
this.form.valid;
this.form.invalid;
this.form.touched;
this.form.dirty;
this.form.pending;
```

## Validation

### Built-in Validators

```typescript
import { Validators } from '@angular/forms';

form = this.fb.group({
  name: ['', [Validators.required]],
  email: ['', [Validators.required, Validators.email]],
  age: [null as number | null, [Validators.min(18), Validators.max(120)]],
  password: ['', [Validators.required, Validators.minLength(8), Validators.maxLength(64)]],
  phone: ['', [Validators.pattern(/^\d{3}-\d{3}-\d{4}$/)]],
});
```

### Conditional Validation

```typescript
form = this.fb.group({
  applyDiscount: [false],
  promoCode: [''],
});

constructor() {
  this.form.controls.applyDiscount.valueChanges.subscribe((enabled) => {
    const promo = this.form.controls.promoCode;
    promo.setValidators(enabled ? [Validators.required] : []);
    promo.updateValueAndValidity({ emitEvent: false });
  });
}
```

### Custom Validators

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export function noSpaces(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    return String(control.value ?? '').includes(' ')
      ? { noSpaces: true }
      : null;
  };
}
```

### Cross-Field Validation

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export function passwordMatch(): ValidatorFn {
  return (group: AbstractControl): ValidationErrors | null => {
    const password = group.get('password')?.value;
    const confirm = group.get('confirmPassword')?.value;
    return password === confirm ? null : { passwordMismatch: true };
  };
}

form = this.fb.group(
  {
    password: ['', [Validators.required]],
    confirmPassword: ['', [Validators.required]],
  },
  { validators: [passwordMatch()] }
);
```

### Async Validation

```typescript
import { AsyncValidatorFn } from '@angular/forms';
import { HttpClient } from '@angular/common/http';
import { catchError, map, of } from 'rxjs';

export function uniqueUsername(http: HttpClient): AsyncValidatorFn {
  return (control) =>
    http.get<{ taken: boolean }>(`/api/check-username?u=${control.value}`).pipe(
      map((res) => (res.taken ? { usernameTaken: true } : null)),
      catchError(() => of(null))
    );
}
```

## Conditional Fields

### Hidden Fields

```html
<label>
  <input type="checkbox" formControlName="isPublic" />
  Public profile
</label>

@if (form.controls.isPublic.value) {
  <input formControlName="publicUrl" placeholder="Public URL" />
}
```

### Disabled Fields

```typescript
this.form.controls.total.valueChanges.subscribe((total) => {
  const coupon = this.form.controls.couponCode;
  if ((total ?? 0) < 50) {
    coupon.disable({ emitEvent: false });
  } else {
    coupon.enable({ emitEvent: false });
  }
});
```

### Readonly Fields

```html
<input
  formControlName="username"
  [readonly]="isEditMode"
/>
```

## Form Submission

```typescript
isSubmitting = false;

async onSubmit() {
  if (this.form.invalid) {
    this.form.markAllAsTouched();
    return;
  }

  this.isSubmitting = true;
  try {
    await this.api.save(this.form.getRawValue());
    this.form.reset({ email: '', password: '' });
  } finally {
    this.isSubmitting = false;
  }
}
```

## Arrays and Dynamic Fields

```typescript
import { FormArray } from '@angular/forms';

form = this.fb.group({
  items: this.fb.array([this.createItem()]),
});

get items(): FormArray {
  return this.form.controls.items;
}

private createItem() {
  return this.fb.group({
    product: ['', Validators.required],
    quantity: [1, [Validators.required, Validators.min(1)]],
  });
}

addItem() {
  this.items.push(this.createItem());
}

removeItem(index: number) {
  this.items.removeAt(index);
}
```

```html
<div formArrayName="items">
  @for (item of items.controls; track $index; let i = $index) {
    <div [formGroupName]="i">
      <input formControlName="product" />
      <input formControlName="quantity" type="number" />
      <button type="button" (click)="removeItem(i)">Remove</button>
    </div>
  }
</div>
<button type="button" (click)="addItem()">Add Item</button>
```

## Displaying Errors

```html
<input formControlName="email" />

@if (form.controls.email.touched && form.controls.email.invalid) {
  <ul class="errors">
    @if (form.controls.email.errors?.['required']) {
      <li>Email is required</li>
    }
    @if (form.controls.email.errors?.['email']) {
      <li>Invalid email address</li>
    }
  </ul>
}
```

## Styling Based on State

```html
<input
  formControlName="email"
  [class.is-invalid]="form.controls.email.touched && form.controls.email.invalid"
  [class.is-valid]="form.controls.email.touched && form.controls.email.valid"
/>
```

## Reset Form

```typescript
this.form.reset({
  email: '',
  password: '',
});
this.form.markAsPristine();
this.form.markAsUntouched();
```

For more Reactive Forms patterns, see [references/form-patterns.md](references/form-patterns.md).
