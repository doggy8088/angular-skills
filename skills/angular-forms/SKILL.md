---
name: angular-forms
description: Build forms in Angular 12 using Reactive Forms (primary) and Template-driven Forms when needed. Use for form creation, validation, dynamic form arrays, and submission flows. Triggers on implementing forms, adding validation, creating multi-step forms, or building conditional form UI with Angular 12 APIs.
---

# Angular Forms (Angular 12)

Use Angular 12 form APIs from `@angular/forms`.

- Prefer **Reactive Forms** for non-trivial forms.
- Use **Template-driven Forms** for small/simple screens.
- Keep validation, submission, and error display explicit in component logic.

## Basic Setup

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';

import { AppComponent } from './app.component';
import { LoginComponent } from './login.component';

@NgModule({
  declarations: [AppComponent, LoginComponent],
  imports: [BrowserModule, FormsModule, ReactiveFormsModule],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

## Reactive Form: Login Example

```typescript
import { Component } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-login',
  template: `
    <form [formGroup]="loginForm" (ngSubmit)="submit()">
      <label>
        Email
        <input type="email" formControlName="email" />
      </label>
      <p class="error" *ngIf="email.invalid && (email.dirty || email.touched)">
        Enter a valid email address.
      </p>

      <label>
        Password
        <input type="password" formControlName="password" />
      </label>
      <p class="error" *ngIf="password.invalid && (password.dirty || password.touched)">
        Password must be at least 8 characters.
      </p>

      <button type="submit" [disabled]="loginForm.invalid">Login</button>
    </form>
  `,
})
export class LoginComponent {
  loginForm: FormGroup = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  constructor(private fb: FormBuilder) {}

  get email() {
    return this.loginForm.get('email')!;
  }

  get password() {
    return this.loginForm.get('password')!;
  }

  submit(): void {
    if (this.loginForm.invalid) {
      this.loginForm.markAllAsTouched();
      return;
    }

    console.log('Submit payload:', this.loginForm.value);
  }
}
```

## Validation Patterns

### Built-in Validators

```typescript
this.profileForm = this.fb.group({
  displayName: ['', [Validators.required, Validators.maxLength(50)]],
  age: [null, [Validators.min(18), Validators.max(120)]],
  phone: ['', [Validators.pattern(/^\d{3}-\d{3}-\d{4}$/)]],
});
```

### Cross-Field Validator

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export const passwordsMatch: ValidatorFn = (
  group: AbstractControl
): ValidationErrors | null => {
  const password = group.get('password')?.value;
  const confirm = group.get('confirmPassword')?.value;
  return password === confirm ? null : { passwordMismatch: true };
};

this.passwordForm = this.fb.group(
  {
    password: ['', Validators.required],
    confirmPassword: ['', Validators.required],
  },
  { validators: passwordsMatch }
);
```

### Async Validator

```typescript
import { AbstractControl, AsyncValidatorFn, ValidationErrors } from '@angular/forms';
import { Observable, of } from 'rxjs';
import { catchError, map } from 'rxjs/operators';

usernameAvailable(api: UsersApiService): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    return api.checkUsername(control.value).pipe(
      map((isTaken) => (isTaken ? { usernameTaken: true } : null)),
      catchError(() => of(null))
    );
  };
}
```

## Dynamic Fields with FormArray

```typescript
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';

orderForm: FormGroup = this.fb.group({
  customer: ['', Validators.required],
  items: this.fb.array([this.createItem()]),
});

constructor(private fb: FormBuilder) {}

get items(): FormArray {
  return this.orderForm.get('items') as FormArray;
}

createItem(): FormGroup {
  return this.fb.group({
    product: ['', Validators.required],
    quantity: [1, [Validators.required, Validators.min(1)]],
  });
}

addItem(): void {
  this.items.push(this.createItem());
}

removeItem(index: number): void {
  this.items.removeAt(index);
}
```

```html
<div formArrayName="items">
  <div *ngFor="let item of items.controls; let i = index" [formGroupName]="i">
    <input formControlName="product" placeholder="Product" />
    <input type="number" formControlName="quantity" />
    <button type="button" (click)="removeItem(i)">Remove</button>
  </div>
</div>
<button type="button" (click)="addItem()">Add item</button>
```

## Template-driven Form (Simple Screens)

```html
<form #profileForm="ngForm" (ngSubmit)="save(profileForm)">
  <input name="name" [(ngModel)]="model.name" required />
  <input name="email" [(ngModel)]="model.email" email />
  <button type="submit" [disabled]="profileForm.invalid">Save</button>
</form>
```

## Submission and Reset

```typescript
save(): void {
  if (this.orderForm.invalid) {
    this.orderForm.markAllAsTouched();
    return;
  }

  this.api.submitOrder(this.orderForm.value).subscribe(() => {
    this.orderForm.reset();
    this.items.clear();
    this.items.push(this.createItem());
  });
}
```

For Angular 12 details, see [Reactive Forms](https://v12.angular.io/guide/reactive-forms) and [Forms Overview](https://v12.angular.io/guide/forms-overview).

