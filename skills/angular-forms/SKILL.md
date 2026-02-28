---
name: angular-forms
description: Build forms in Angular 16 using Reactive Forms. Use for typed form models, validation, dynamic fields with FormArray, async validation, and robust submission flows.
---

# Angular Reactive Forms (Angular 16)

For Angular 16 compatibility, use **Reactive Forms** from `@angular/forms`.

## Basic Setup

```typescript
import { CommonModule } from '@angular/common';
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-login',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <label>
        Email
        <input type="email" formControlName="email" />
      </label>
      <p class="error" *ngIf="email.invalid && (email.touched || email.dirty)">
        <span *ngIf="email.hasError('required')">Email is required.</span>
        <span *ngIf="email.hasError('email')">Enter a valid email.</span>
      </p>

      <label>
        Password
        <input type="password" formControlName="password" />
      </label>
      <p class="error" *ngIf="password.invalid && (password.touched || password.dirty)">
        <span *ngIf="password.hasError('required')">Password is required.</span>
        <span *ngIf="password.hasError('minlength')">Minimum 8 characters.</span>
      </p>

      <button type="submit" [disabled]="form.invalid">Login</button>
    </form>
  `,
})
export class LoginComponent {
  private fb = inject(FormBuilder);

  form = this.fb.nonNullable.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  get email() {
    return this.form.controls.email;
  }

  get password() {
    return this.form.controls.password;
  }

  submit(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    const credentials = this.form.getRawValue();
    console.log('Submit', credentials);
  }
}
```

## Common Validators

```typescript
form = this.fb.group({
  name: ['', [Validators.required, Validators.minLength(2)]],
  email: ['', [Validators.required, Validators.email]],
  age: [null, [Validators.min(18), Validators.max(120)]],
  website: ['', [Validators.pattern(/^https?:\/\/.+/)]],
});
```

## Cross-Field Validation

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export const passwordMatchValidator: ValidatorFn = (
  control: AbstractControl
): ValidationErrors | null => {
  const password = control.get('password')?.value;
  const confirmPassword = control.get('confirmPassword')?.value;

  return password === confirmPassword ? null : { passwordMismatch: true };
};

form = this.fb.group(
  {
    password: ['', [Validators.required, Validators.minLength(8)]],
    confirmPassword: ['', Validators.required],
  },
  { validators: [passwordMatchValidator] }
);
```

Template error display:

```html
<p *ngIf="form.hasError('passwordMismatch') && form.touched">
  Passwords do not match.
</p>
```

## Async Validator

```typescript
import { AbstractControl, AsyncValidatorFn, ValidationErrors } from '@angular/forms';
import { HttpClient } from '@angular/common/http';
import { inject } from '@angular/core';
import { Observable, of } from 'rxjs';
import { catchError, map } from 'rxjs/operators';

export function usernameAvailableValidator(): AsyncValidatorFn {
  const http = inject(HttpClient);

  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    if (!control.value) return of(null);

    return http.get<{ available: boolean }>('/api/users/check-username', {
      params: { username: control.value },
    }).pipe(
      map(res => (res.available ? null : { usernameTaken: true })),
      catchError(() => of(null))
    );
  };
}

form = this.fb.group({
  username: ['', {
    validators: [Validators.required],
    asyncValidators: [usernameAvailableValidator()],
    updateOn: 'blur',
  }],
});
```

## Dynamic Fields with FormArray

```typescript
import { FormArray, FormBuilder, Validators } from '@angular/forms';

type ItemForm = ReturnType<OrderComponent['createItemForm']>;

@Component({...})
export class OrderComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    customerName: ['', Validators.required],
    items: this.fb.array<ItemForm>([this.createItemForm()]),
  });

  get items(): FormArray<ItemForm> {
    return this.form.controls.items;
  }

  createItemForm() {
    return this.fb.nonNullable.group({
      product: ['', Validators.required],
      quantity: [1, [Validators.required, Validators.min(1)]],
    });
  }

  addItem(): void {
    this.items.push(this.createItemForm());
  }

  removeItem(index: number): void {
    this.items.removeAt(index);
  }
}
```

Template:

```html
<form [formGroup]="form" (ngSubmit)="submit()">
  <div formArrayName="items">
    <div *ngFor="let item of items.controls; let i = index" [formGroupName]="i">
      <input formControlName="product" placeholder="Product" />
      <input formControlName="quantity" type="number" min="1" />
      <button type="button" (click)="removeItem(i)">Remove</button>
    </div>
  </div>

  <button type="button" (click)="addItem()">Add Item</button>
  <button type="submit">Submit</button>
</form>
```

## Patch, Reset, and Submission Flow

```typescript
loadUser(user: UserProfile): void {
  this.form.patchValue({
    email: user.email,
    name: user.name,
  });
}

resetForm(): void {
  this.form.reset({
    email: '',
    name: '',
  });
}

submit(): void {
  if (this.form.invalid) {
    this.form.markAllAsTouched();
    return;
  }

  const payload = this.form.getRawValue();
  this.api.save(payload).subscribe();
}
```

## Practical Rules

- Prefer Reactive Forms for complex validation and dynamic form structures.
- Keep validation logic in validators, not inline in submit handlers.
- Use `markAllAsTouched()` before blocking submit so users can see errors.
- Use `FormArray` for repeatable sections and keep add/remove logic in the component class.
