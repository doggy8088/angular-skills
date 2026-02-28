---
name: angular-forms
description: Build forms in Angular 10 using Reactive Forms and template-driven patterns with validators.
---

# Angular Forms (Angular 10)

Use Reactive Forms by default in Angular 10, and template-driven forms for simpler screens.

## Module Setup

```typescript
@NgModule({
  imports: [BrowserModule, FormsModule, ReactiveFormsModule]
})
export class AppModule {}
```

## Reactive Form Setup

```typescript
@Component({
  selector: 'app-login-form',
  templateUrl: './login-form.component.html'
})
export class LoginFormComponent {
  loginForm: FormGroup;

  constructor(private fb: FormBuilder) {
    this.loginForm = this.fb.group({
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(8)]],
      rememberMe: [false]
    });
  }

  submit(): void {
    if (this.loginForm.invalid) {
      this.loginForm.markAllAsTouched();
      return;
    }

    console.log(this.loginForm.value);
  }
}
```

```html
<form [formGroup]="loginForm" (ngSubmit)="submit()">
  <input type="email" formControlName="email" />
  <div *ngIf="loginForm.get('email').touched && loginForm.get('email').invalid">
    <span *ngIf="loginForm.get('email').errors?.required">Email is required</span>
    <span *ngIf="loginForm.get('email').errors?.email">Email is invalid</span>
  </div>

  <input type="password" formControlName="password" />
  <button type="submit">Sign in</button>
</form>
```

## FormArray for Dynamic Items

```typescript
get items(): FormArray {
  return this.orderForm.get('items') as FormArray;
}

addItem(): void {
  this.items.push(
    this.fb.group({
      name: ['', Validators.required],
      quantity: [1, [Validators.required, Validators.min(1)]]
    })
  );
}
```

## Template-Driven Form

```html
<form #profileForm="ngForm" (ngSubmit)="save(profileForm)">
  <input name="displayName" [(ngModel)]="model.displayName" required />
  <input name="phone" [(ngModel)]="model.phone" />
  <button type="submit" [disabled]="profileForm.invalid">Save</button>
</form>
```

## Custom Validator

```typescript
export function forbiddenNameValidator(forbidden: string): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    return control.value === forbidden ? { forbiddenName: true } : null;
  };
}
```

## ControlValueAccessor

Use `ControlValueAccessor` for reusable custom inputs so they integrate with Reactive Forms and template-driven forms.
