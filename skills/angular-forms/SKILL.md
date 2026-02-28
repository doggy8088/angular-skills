---
name: angular-forms
description: Build forms in Angular 9 using Reactive Forms and template-driven patterns with Angular validators.
---

# Angular Forms (Angular 9)

Use Reactive Forms by default in Angular 9, and use template-driven forms for simple cases.

## Reactive Form Setup

```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-login-form',
  templateUrl: './login-form.component.html'
})
export class LoginFormComponent implements OnInit {
  loginForm: FormGroup;

  constructor(private readonly fb: FormBuilder) {
    this.loginForm = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(8)]],
      rememberMe: [false]
    });
  }

  ngOnInit(): void {}

  submit(): void {
    if (this.loginForm.invalid) {
      this.loginForm.markAllAsTouched();
      return;
    }

    const credentials = this.loginForm.value;
    console.log(credentials);
  }
}
```

```html
<form [formGroup]="loginForm" (ngSubmit)="submit()">
  <label>
    Email
    <input type="email" formControlName="email" />
  </label>
  <p *ngIf="loginForm.get('email')?.touched && loginForm.get('email')?.errors?.required">
    Email is required.
  </p>
  <p *ngIf="loginForm.get('email')?.touched && loginForm.get('email')?.errors?.email">
    Enter a valid email.
  </p>

  <label>
    Password
    <input type="password" formControlName="password" />
  </label>
  <p *ngIf="loginForm.get('password')?.touched && loginForm.get('password')?.errors?.minlength">
    Password must be at least 8 characters.
  </p>

  <label>
    <input type="checkbox" formControlName="rememberMe" /> Remember me
  </label>

  <button type="submit">Login</button>
</form>
```

## Dynamic Fields with FormArray

```typescript
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';

export class OrderFormComponent {
  orderForm: FormGroup;

  constructor(private readonly fb: FormBuilder) {
    this.orderForm = this.fb.group({
      customerName: ['', Validators.required],
      items: this.fb.array([this.createItem()])
    });
  }

  get items(): FormArray {
    return this.orderForm.get('items') as FormArray;
  }

  createItem(): FormGroup {
    return this.fb.group({
      product: ['', Validators.required],
      quantity: [1, [Validators.required, Validators.min(1)]]
    });
  }

  addItem(): void {
    this.items.push(this.createItem());
  }

  removeItem(index: number): void {
    this.items.removeAt(index);
  }
}
```

## Custom Validator

```typescript
import { AbstractControl, ValidationErrors } from '@angular/forms';

export function noWhitespace(control: AbstractControl): ValidationErrors | null {
  const value = (control.value || '') as string;
  return value.trim().length === value.length ? null : { whitespace: true };
}
```

## Template-Driven Form (Simple Case)

```html
<form #profileForm="ngForm" (ngSubmit)="save(profileForm)">
  <input name="displayName" [(ngModel)]="model.displayName" required />
  <input name="city" [(ngModel)]="model.city" />
  <button type="submit" [disabled]="profileForm.invalid">Save</button>
</form>
```

For more form patterns, see [references/form-patterns.md](references/form-patterns.md).

