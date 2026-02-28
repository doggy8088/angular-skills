---
name: angular-forms
description: Build forms in Angular 11 using Reactive Forms and Template-driven Forms. Use for creating validated forms, dynamic FormArray fields, custom validators, and form submission patterns. Triggers on form implementation, validation, multi-step workflows, or migration away from signal-based forms. Do not use @angular/forms/signals APIs in Angular 11.
---

# Angular 11 Forms

Angular 11 form APIs are in `@angular/forms` and come in two styles:
- Reactive Forms (recommended for complex state and dynamic forms)
- Template-driven Forms (good for simple forms)

## Module Setup

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';

@NgModule({
  declarations: [AppComponent, LoginComponent, ProfileComponent],
  imports: [BrowserModule, FormsModule, ReactiveFormsModule],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

## Reactive Forms

### Basic FormGroup + validation

```typescript
import { Component } from '@angular/core';
import { FormControl, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html'
})
export class LoginComponent {
  loginForm = new FormGroup({
    email: new FormControl('', [Validators.required, Validators.email]),
    password: new FormControl('', [Validators.required, Validators.minLength(8)])
  });

  onSubmit(): void {
    if (this.loginForm.invalid) {
      this.loginForm.markAllAsTouched();
      return;
    }

    const credentials = this.loginForm.value;
    console.log('Submitting', credentials);
  }
}
```

```html
<form [formGroup]="loginForm" (ngSubmit)="onSubmit()">
  <label>
    Email
    <input type="email" formControlName="email" />
  </label>
  <div *ngIf="loginForm.get('email')?.touched && loginForm.get('email')?.invalid">
    <small *ngIf="loginForm.get('email')?.errors?.required">Email is required.</small>
    <small *ngIf="loginForm.get('email')?.errors?.email">Enter a valid email.</small>
  </div>

  <label>
    Password
    <input type="password" formControlName="password" />
  </label>
  <div *ngIf="loginForm.get('password')?.touched && loginForm.get('password')?.invalid">
    <small *ngIf="loginForm.get('password')?.errors?.required">Password is required.</small>
    <small *ngIf="loginForm.get('password')?.errors?.minlength">Minimum 8 characters.</small>
  </div>

  <button type="submit" [disabled]="loginForm.pending">Login</button>
</form>
```

### FormBuilder pattern

```typescript
import { Component } from '@angular/core';
import { FormBuilder, Validators } from '@angular/forms';

@Component({
  selector: 'app-profile',
  template: `...`
})
export class ProfileComponent {
  constructor(private fb: FormBuilder) {}

  profileForm = this.fb.group({
    name: ['', Validators.required],
    age: [null, [Validators.min(18), Validators.max(120)]],
    newsletter: [false]
  });
}
```

### Cross-field validation

```typescript
import { FormBuilder, FormGroup, ValidationErrors, Validators } from '@angular/forms';

function passwordMatchValidator(group: FormGroup): ValidationErrors | null {
  const password = group.get('password')?.value;
  const confirmPassword = group.get('confirmPassword')?.value;
  return password === confirmPassword ? null : { passwordMismatch: true };
}

this.passwordForm = this.fb.group(
  {
    password: ['', [Validators.required, Validators.minLength(8)]],
    confirmPassword: ['', Validators.required]
  },
  { validators: passwordMatchValidator }
);
```

### Async validator

```typescript
import { AbstractControl, AsyncValidatorFn, ValidationErrors } from '@angular/forms';
import { Observable, of } from 'rxjs';
import { catchError, map } from 'rxjs/operators';

function usernameTakenValidator(api: UsersApiService): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    if (!control.value) return of(null);

    return api.checkUsername(control.value).pipe(
      map(isTaken => (isTaken ? { usernameTaken: true } : null)),
      catchError(() => of(null))
    );
  };
}
```

### Dynamic fields with FormArray

```typescript
import { FormArray, FormBuilder, FormGroup, Validators } from '@angular/forms';

export class OrderComponent {
  constructor(private fb: FormBuilder) {}

  orderForm = this.fb.group({
    items: this.fb.array([this.createItem()])
  });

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

```html
<form [formGroup]="orderForm">
  <div formArrayName="items">
    <div *ngFor="let item of items.controls; let i = index" [formGroupName]="i">
      <input formControlName="product" placeholder="Product" />
      <input formControlName="quantity" type="number" />
      <button type="button" (click)="removeItem(i)">Remove</button>
    </div>
  </div>
  <button type="button" (click)="addItem()">Add Item</button>
</form>
```

## Template-driven Forms

Use template-driven forms for simpler UIs where model + template validation is enough.

```typescript
import { Component } from '@angular/core';
import { NgForm } from '@angular/forms';

@Component({
  selector: 'app-contact',
  templateUrl: './contact.component.html'
})
export class ContactComponent {
  model = {
    name: '',
    email: '',
    message: '',
    newsletter: false
  };

  onSubmit(form: NgForm): void {
    if (form.invalid) return;

    console.log('Submitting', this.model);
    form.resetForm({
      name: '',
      email: '',
      message: '',
      newsletter: false
    });
  }
}
```

```html
<form #contactForm="ngForm" (ngSubmit)="onSubmit(contactForm)">
  <label>
    Name
    <input name="name" [(ngModel)]="model.name" required #nameModel="ngModel" />
  </label>
  <small *ngIf="nameModel.touched && nameModel.invalid">Name is required.</small>

  <label>
    Email
    <input name="email" [(ngModel)]="model.email" required email #emailModel="ngModel" />
  </label>
  <small *ngIf="emailModel.touched && emailModel.errors?.required">Email is required.</small>
  <small *ngIf="emailModel.touched && emailModel.errors?.email">Enter a valid email.</small>

  <label>
    Message
    <textarea name="message" [(ngModel)]="model.message" minlength="10"></textarea>
  </label>

  <button type="submit" [disabled]="contactForm.invalid">Send</button>
</form>
```

## Value and status streams

Reactive forms expose RxJS streams for dependent UI logic:

```typescript
this.loginForm.valueChanges.subscribe(value => {
  console.log('Form value changed', value);
});

this.loginForm.statusChanges.subscribe(status => {
  console.log('Form status', status); // VALID | INVALID | PENDING | DISABLED
});
```

Prefer `async` pipe or managed subscriptions (`takeUntil`) in components with long-lived streams.

## Angular 11 compatibility rules

- Use `FormsModule` and `ReactiveFormsModule` from `@angular/forms`.
- Use `*ngIf` / `*ngFor` in templates.
- Do not use `@angular/forms/signals`, `form()`, `FormField`, `submit()`, or signal-based form APIs.
