---
name: angular-forms
description: Build forms in Angular 13 with Reactive Forms (ReactiveFormsModule, FormGroup, FormControl, FormArray, Validators, and custom validator patterns). Use for validation-heavy forms, dynamic controls, and predictable submit flows in Angular 13 applications.
---

# Angular 13 Reactive Forms

Use Reactive Forms as the default forms approach in Angular 13. Build forms with `ReactiveFormsModule`, `FormGroup`, `FormControl`, `FormArray`, and `Validators`.

## Setup: ReactiveFormsModule

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { ReactiveFormsModule } from '@angular/forms';

@NgModule({
  declarations: [LoginComponent],
  imports: [BrowserModule, ReactiveFormsModule],
})
export class AppModule {}
```

## FormGroup + FormControl

```typescript
import { Component } from '@angular/core';
import { FormControl, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-login',
  template: `
    <form [formGroup]="loginForm" (ngSubmit)="onSubmit()">
      <input type="email" formControlName="email" />
      <div *ngIf="email.touched && email.hasError('required')">Email is required</div>
      <div *ngIf="email.touched && email.hasError('email')">Enter a valid email</div>

      <input type="password" formControlName="password" />
      <div *ngIf="password.touched && password.hasError('required')">Password is required</div>
      <div *ngIf="password.touched && password.hasError('minlength')">Minimum 8 characters</div>

      <button type="submit" [disabled]="loginForm.invalid">Login</button>
    </form>
  `,
})
export class LoginComponent {
  loginForm = new FormGroup({
    email: new FormControl('', [Validators.required, Validators.email]),
    password: new FormControl('', [Validators.required, Validators.minLength(8)]),
  });

  get email(): FormControl {
    return this.loginForm.get('email') as FormControl;
  }

  get password(): FormControl {
    return this.loginForm.get('password') as FormControl;
  }

  onSubmit(): void {
    if (this.loginForm.invalid) {
      this.loginForm.markAllAsTouched();
      return;
    }

    const value = this.loginForm.value;
    console.log('submit', value);
  }
}
```

## FormArray for Dynamic Fields

```typescript
import { Component } from '@angular/core';
import { FormArray, FormControl, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-order',
  template: `
    <form [formGroup]="orderForm">
      <div formArrayName="items">
        <div *ngFor="let group of items.controls; let i = index" [formGroupName]="i">
          <input formControlName="product" placeholder="Product" />
          <input formControlName="quantity" type="number" />
          <button type="button" (click)="removeItem(i)">Remove</button>
        </div>
      </div>

      <button type="button" (click)="addItem()">Add Item</button>
    </form>
  `,
})
export class OrderComponent {
  orderForm = new FormGroup({
    items: new FormArray([this.createItemGroup()]),
  });

  get items(): FormArray {
    return this.orderForm.get('items') as FormArray;
  }

  createItemGroup(): FormGroup {
    return new FormGroup({
      product: new FormControl('', Validators.required),
      quantity: new FormControl(1, [Validators.required, Validators.min(1)]),
    });
  }

  addItem(): void {
    this.items.push(this.createItemGroup());
  }

  removeItem(index: number): void {
    this.items.removeAt(index);
  }
}
```

## Built-in Validators

Use `Validators` for common rules:
- `Validators.required`
- `Validators.email`
- `Validators.min` / `Validators.max`
- `Validators.minLength` / `Validators.maxLength`
- `Validators.pattern`

## Custom Validator Patterns

### Control-level ValidatorFn

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export function forbiddenWordValidator(word: string): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = (control.value || '').toString().toLowerCase();
    return value.includes(word.toLowerCase())
      ? { forbiddenWord: { word } }
      : null;
  };
}
```

### Cross-field FormGroup ValidatorFn

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export const passwordMatchValidator: ValidatorFn = (
  group: AbstractControl
): ValidationErrors | null => {
  const password = group.get('password')?.value;
  const confirmPassword = group.get('confirmPassword')?.value;
  return password === confirmPassword ? null : { passwordMismatch: true };
};

// usage
const form = new FormGroup(
  {
    password: new FormControl('', Validators.required),
    confirmPassword: new FormControl('', Validators.required),
  },
  { validators: passwordMatchValidator }
);
```

## Do not use in Angular 13

These are newer Angular features and are not Angular 13 defaults:
- `@angular/forms/signals` APIs (`form()`, `FormField`, `required()`, `submit()`, `validateHttp()`)
- Signals APIs (`signal()`, `computed()`, `effect()`, `linkedSignal()`)
- Resource APIs (`resource()`, `httpResource()`)
- Built-in template control flow (`@if`, `@for`, `@switch`) — use `*ngIf`, `*ngFor`, `*ngSwitch`
- Standalone/bootstrap APIs introduced after Angular 13 (`bootstrapApplication`, `ApplicationConfig`, `input()`, `output()`)
