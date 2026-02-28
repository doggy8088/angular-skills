---
name: angular-forms
description: Build forms in Angular 15 using Reactive Forms and Template-driven Forms. Use for form creation, validation, field state management, and dynamic forms with FormArray. Triggers on form implementation, adding validation, multi-step forms, and conditional fields in Angular 15 apps.
---

# Angular Forms (v15)

Build production-ready forms in Angular 15 with Reactive Forms and Template-driven Forms.

## Pick a Form Strategy

- **Reactive Forms**: best for complex validation, dynamic fields, and explicit TypeScript form models.
- **Template-driven Forms**: best for simple forms and quick UI-first workflows.

## Reactive Forms - Basic Setup

```typescript
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-login',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="loginForm" (ngSubmit)="submit()">
      <label>
        Email
        <input type="email" formControlName="email" />
      </label>
      <p *ngIf="email.invalid && (email.dirty || email.touched)">
        Enter a valid email address.
      </p>

      <label>
        Password
        <input type="password" formControlName="password" />
      </label>
      <p *ngIf="password.invalid && (password.dirty || password.touched)">
        Password is required (min 8 chars).
      </p>

      <button type="submit" [disabled]="loginForm.invalid">Login</button>
    </form>
  `,
})
export class LoginComponent {
  private fb = inject(FormBuilder);

  loginForm = this.fb.nonNullable.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
  });

  get email() {
    return this.loginForm.controls.email;
  }

  get password() {
    return this.loginForm.controls.password;
  }

  submit() {
    if (this.loginForm.invalid) {
      this.loginForm.markAllAsTouched();
      return;
    }

    const credentials = this.loginForm.getRawValue();
    console.log('Submitting', credentials);
  }
}
```

## Custom and Cross-Field Validation

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

export const passwordMatchValidator: ValidatorFn = (
  control: AbstractControl
): ValidationErrors | null => {
  const password = control.get('password')?.value;
  const confirmPassword = control.get('confirmPassword')?.value;
  return password === confirmPassword ? null : { passwordMismatch: true };
};

this.signupForm = this.fb.group(
  {
    password: ['', [Validators.required]],
    confirmPassword: ['', [Validators.required]],
  },
  { validators: passwordMatchValidator }
);
```

```html
<p *ngIf="signupForm.hasError('passwordMismatch') && signupForm.touched">
  Passwords do not match.
</p>
```

## Dynamic Fields with FormArray

```typescript
import { FormArray, FormControl, Validators } from '@angular/forms';

items = this.fb.array<FormControl<string>>([
  this.fb.nonNullable.control('', Validators.required),
]);

get itemsArray(): FormArray<FormControl<string>> {
  return this.items;
}

addItem() {
  this.items.push(this.fb.nonNullable.control('', Validators.required));
}

removeItem(index: number) {
  this.items.removeAt(index);
}
```

```html
<div formArrayName="items">
  <div *ngFor="let control of itemsArray.controls; let i = index">
    <input [formControlName]="i" placeholder="Item name" />
    <button type="button" (click)="removeItem(i)">Remove</button>
  </div>
</div>
<button type="button" (click)="addItem()">Add item</button>
```

## Template-driven Forms

```typescript
import { Component } from '@angular/core';
import { FormsModule, NgForm } from '@angular/forms';

@Component({
  selector: 'app-contact',
  standalone: true,
  imports: [FormsModule],
  template: `
    <form #contactForm="ngForm" (ngSubmit)="submit(contactForm)">
      <input
        name="name"
        [(ngModel)]="model.name"
        required
        #name="ngModel"
        placeholder="Name"
      />
      <p *ngIf="name.invalid && name.touched">Name is required.</p>

      <input
        name="email"
        [(ngModel)]="model.email"
        required
        email
        #email="ngModel"
        placeholder="Email"
      />
      <p *ngIf="email.invalid && email.touched">Valid email is required.</p>

      <button type="submit" [disabled]="contactForm.invalid">Send</button>
    </form>
  `,
})
export class ContactComponent {
  model = { name: '', email: '' };

  submit(form: NgForm) {
    if (form.invalid) return;
    console.log(this.model);
    form.resetForm();
  }
}
```

## Conditional UI and Submission

Use Angular 15 structural directives in templates:

```html
<section *ngIf="showAdvanced">
  <!-- advanced fields -->
</section>
```

For failed submissions, call `form.markAllAsTouched()` to show validation errors immediately.

For additional production patterns, see [references/form-patterns.md](references/form-patterns.md).
