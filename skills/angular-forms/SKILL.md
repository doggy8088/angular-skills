---
name: angular-forms
description: Build Angular 14 forms with typed Reactive Forms, NgModule-compatible setup, and practical validation patterns.
---

# Angular 14 Forms

This skill explicitly targets **Angular 14**.

Prefer Reactive Forms with Angular 14 typed APIs:
- Use typed `FormGroup`, `FormControl`, and `FormArray`.
- Use `FormBuilder.nonNullable` for required string/boolean fields.
- Show validation feedback with `*ngIf`.
- Build dynamic collections with typed `FormArray` and `*ngFor`.

## NgModule Setup (Angular 14-safe)

```typescript
import { NgModule } from '@angular/core';
import { ReactiveFormsModule } from '@angular/forms';
import { CommonModule } from '@angular/common';
import { LoginFormComponent } from './login-form.component';

@NgModule({
  declarations: [LoginFormComponent],
  imports: [CommonModule, ReactiveFormsModule],
  exports: [LoginFormComponent],
})
export class FormsFeatureModule {}
```

## Typed Login Form Example

```typescript
import { Component } from '@angular/core';
import { FormBuilder, Validators } from '@angular/forms';

type LoginFormModel = {
  email: string;
  password: string;
  rememberMe: boolean;
};

@Component({
  selector: 'app-login-form',
  templateUrl: './login-form.component.html',
})
export class LoginFormComponent {
  readonly form = this.fb.nonNullable.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [Validators.required, Validators.minLength(8)]],
    rememberMe: [false],
  });

  submitted = false;

  constructor(private fb: FormBuilder) {}

  submit(): void {
    this.submitted = true;

    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    const value: LoginFormModel = this.form.getRawValue();
    console.log('Submitting', value);
  }
}
```

```html
<form [formGroup]="form" (ngSubmit)="submit()" novalidate>
  <label>
    Email
    <input type="email" formControlName="email" />
  </label>
  <p *ngIf="form.controls.email.touched && form.controls.email.hasError('required')">
    Email is required.
  </p>
  <p *ngIf="form.controls.email.touched && form.controls.email.hasError('email')">
    Enter a valid email.
  </p>

  <label>
    Password
    <input type="password" formControlName="password" />
  </label>
  <p *ngIf="form.controls.password.touched && form.controls.password.hasError('minlength')">
    Minimum length is 8 characters.
  </p>

  <label>
    <input type="checkbox" formControlName="rememberMe" />
    Remember me
  </label>

  <button type="submit" [disabled]="form.invalid">Sign in</button>
</form>
```

## Typed FormArray Example

```typescript
import { Component } from '@angular/core';
import { FormArray, FormBuilder, FormControl, Validators } from '@angular/forms';

@Component({
  selector: 'app-tags-form',
  template: `
    <form [formGroup]="form">
      <div formArrayName="tags">
        <div *ngFor="let tagControl of tags.controls; let i = index">
          <input [formControlName]="i" placeholder="Tag" />
          <button type="button" (click)="removeTag(i)">Remove</button>
        </div>
      </div>
      <button type="button" (click)="addTag()">Add tag</button>
    </form>
  `,
})
export class TagsFormComponent {
  readonly form = this.fb.group({
    tags: this.fb.array<FormControl<string>>([
      this.fb.nonNullable.control('angular', Validators.required),
    ]),
  });

  constructor(private fb: FormBuilder) {}

  get tags(): FormArray<FormControl<string>> {
    return this.form.controls.tags;
  }

  addTag(): void {
    this.tags.push(this.fb.nonNullable.control('', Validators.required));
  }

  removeTag(index: number): void {
    this.tags.removeAt(index);
  }
}
```
