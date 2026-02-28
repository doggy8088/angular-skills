---
name: angular-forms
description: Build Angular 8 Reactive Forms with FormGroup, FormControl, FormArray, Validators, custom validators, async validators, and dynamic form patterns.
---

# Angular 8 Reactive Forms

Use this skill for production-ready form handling in Angular 8.

## Angular 8 Compatibility Checklist

- Import `ReactiveFormsModule` in an `NgModule`.
- Build forms with `FormGroup`, `FormControl`, `FormArray`, and `FormBuilder`.
- Use `Validators` plus custom validator functions.
- Keep validation logic in TypeScript and templates focused on state display.
- Avoid experimental APIs and keep patterns class-based.

## 1) Module Setup

```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { ReactiveFormsModule } from '@angular/forms';

import { AppComponent } from './app.component';
import { LoginComponent } from './login.component';

@NgModule({
  declarations: [AppComponent, LoginComponent],
  imports: [BrowserModule, ReactiveFormsModule],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

## 2) Basic Reactive Form (`FormGroup` + `FormControl`)

```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html'
})
export class LoginComponent implements OnInit {
  loginGroup: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit(): void {
    this.loginGroup = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(8)]],
      rememberMe: [false]
    });
  }

  submit(): void {
    if (this.loginGroup.invalid) {
      this.loginGroup.markAllAsTouched();
      return;
    }

    const credentials = this.loginGroup.value;
    console.log('Submit login', credentials);
  }
}
```

```html
<form [formGroup]="loginGroup" (ngSubmit)="submit()">
  <label>Email</label>
  <input type="email" formControlName="email" />
  <div class="error" *ngIf="loginGroup.get('email').touched && loginGroup.get('email').invalid">
    Enter a valid email address.
  </div>

  <label>Password</label>
  <input type="password" formControlName="password" />
  <div class="error" *ngIf="loginGroup.get('password').touched && loginGroup.get('password').invalid">
    Password must be at least 8 characters.
  </div>

  <label>
    <input type="checkbox" formControlName="rememberMe" />
    Remember me
  </label>

  <button type="submit" [disabled]="loginGroup.pending">Sign in</button>
</form>
```

## 3) Custom Synchronous Validators

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export function strongPasswordValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = control.value || '';
    const hasUpper = /[A-Z]/.test(value);
    const hasNumber = /[0-9]/.test(value);

    return hasUpper && hasNumber ? null : { strongPassword: true };
  };
}
```

Apply it:

```typescript
this.accountGroup = this.fb.group({
  password: ['', [Validators.required, strongPasswordValidator()]]
});
```

## 4) Cross-Field Validation at Group Level

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export function matchFieldsValidator(sourceKey: string, targetKey: string): ValidatorFn {
  return (group: AbstractControl): ValidationErrors | null => {
    const sourceCtrl = group.get(sourceKey);
    const targetCtrl = group.get(targetKey);

    if (!sourceCtrl || !targetCtrl) {
      return null;
    }

    return sourceCtrl.value === targetCtrl.value ? null : { fieldMismatch: true };
  };
}
```

```typescript
this.passwordGroup = this.fb.group(
  {
    password: ['', Validators.required],
    confirmPassword: ['', Validators.required]
  },
  { validators: matchFieldsValidator('password', 'confirmPassword') }
);
```

```html
<div class="error" *ngIf="passwordGroup.touched && passwordGroup.errors?.fieldMismatch">
  Password fields must match.
</div>
```

## 5) Async Validators

```typescript
import { AbstractControl, AsyncValidatorFn, ValidationErrors } from '@angular/forms';
import { Observable, of } from 'rxjs';
import { catchError, first, map, switchMap } from 'rxjs/operators';

export function usernameAvailableValidator(userService: UserService): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    if (!control.value) {
      return of(null);
    }

    return of(control.value).pipe(
      switchMap((username: string) => userService.isUsernameAvailable(username)),
      map((isAvailable: boolean) => (isAvailable ? null : { usernameTaken: true })),
      catchError(() => of(null)),
      first()
    );
  };
}
```

```typescript
this.signupGroup = this.fb.group({
  username: [
    '',
    [Validators.required],
    [usernameAvailableValidator(this.userService)]
  ]
});
```

## 6) Dynamic Rows with `FormArray`

```typescript
import { Component, OnInit } from '@angular/core';
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-order-items',
  templateUrl: './order-items.component.html'
})
export class OrderItemsComponent implements OnInit {
  orderGroup: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit(): void {
    this.orderGroup = this.fb.group({
      customerName: ['', Validators.required],
      items: this.fb.array([this.createItemGroup()])
    });
  }

  get items(): FormArray {
    return this.orderGroup.get('items') as FormArray;
  }

  createItemGroup(): FormGroup {
    return this.fb.group({
      product: ['', Validators.required],
      quantity: [1, [Validators.required, Validators.min(1)]]
    });
  }

  addItem(): void {
    this.items.push(this.createItemGroup());
  }

  removeItem(index: number): void {
    this.items.removeAt(index);
  }

  submit(): void {
    if (this.orderGroup.invalid) {
      this.orderGroup.markAllAsTouched();
      return;
    }

    console.log('Order payload', this.orderGroup.value);
  }
}
```

```html
<form [formGroup]="orderGroup" (ngSubmit)="submit()">
  <input formControlName="customerName" placeholder="Customer name" />

  <div formArrayName="items">
    <div *ngFor="let itemCtrl of items.controls; let i = index" [formGroupName]="i">
      <input formControlName="product" placeholder="Product" />
      <input formControlName="quantity" type="number" />
      <button type="button" (click)="removeItem(i)">Remove</button>
    </div>
  </div>

  <button type="button" (click)="addItem()">Add item</button>
  <button type="submit">Submit order</button>
</form>
```

## 7) Dynamic Form Creation from Metadata

```typescript
import { FormControl, FormGroup, ValidatorFn, Validators } from '@angular/forms';

interface FieldConfig {
  key: string;
  required?: boolean;
  minLength?: number;
}

buildGroup(config: FieldConfig[]): FormGroup {
  const controls: { [key: string]: FormControl } = {};

  config.forEach(field => {
    const validators: ValidatorFn[] = [];

    if (field.required) {
      validators.push(Validators.required);
    }

    if (field.minLength) {
      validators.push(Validators.minLength(field.minLength));
    }

    controls[field.key] = new FormControl('', validators);
  });

  return new FormGroup(controls);
}
```

This is useful for admin-driven forms or questionnaire screens.

## 8) Submission and Reset Pattern

```typescript
save(): void {
  if (this.profileGroup.invalid) {
    this.profileGroup.markAllAsTouched();
    return;
  }

  this.api.saveProfile(this.profileGroup.value).subscribe(() => {
    this.profileGroup.reset({
      displayName: '',
      newsletter: false
    });
  });
}
```

Prefer this flow in Angular 8 projects:
1. Validate and touch controls.
2. Send `FormGroup.value` to the API.
3. Reset with explicit defaults.
