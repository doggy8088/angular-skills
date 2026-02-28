# Angular Forms - Custom ControlValueAccessor Pattern

## Table of Contents
- [Custom Rating Control](#custom-rating-control)
- [Using the Control in a Reactive Form](#using-the-control-in-a-reactive-form)

## Custom Rating Control

Build reusable controls with `ControlValueAccessor` for Angular 17 Reactive Forms.

```typescript
import { Component, forwardRef, signal } from '@angular/core';
import { ControlValueAccessor, NG_VALUE_ACCESSOR } from '@angular/forms';

@Component({
  standalone: true,
  selector: 'app-rating-input',
  template: `
    <div class="stars">
      @for (star of stars(); track star) {
        <button type="button" (click)="select(star)" [class.active]="star <= value()">★</button>
      }
    </div>
  `,
  providers: [
    {
      provide: NG_VALUE_ACCESSOR,
      useExisting: forwardRef(() => RatingInputComponent),
      multi: true,
    },
  ],
})
export class RatingInputComponent implements ControlValueAccessor {
  stars = signal([1, 2, 3, 4, 5]);
  value = signal(0);
  disabled = signal(false);

  private onChange: (value: number) => void = () => {};
  private onTouched: () => void = () => {};

  writeValue(value: number): void {
    this.value.set(value ?? 0);
  }

  registerOnChange(fn: (value: number) => void): void {
    this.onChange = fn;
  }

  registerOnTouched(fn: () => void): void {
    this.onTouched = fn;
  }

  setDisabledState(isDisabled: boolean): void {
    this.disabled.set(isDisabled);
  }

  select(value: number): void {
    if (this.disabled()) return;
    this.value.set(value);
    this.onChange(value);
    this.onTouched();
  }
}
```

## Using the Control in a Reactive Form

```typescript
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  standalone: true,
  selector: 'app-rating-form',
  imports: [ReactiveFormsModule, RatingInputComponent],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <app-rating-input formControlName="rating" />
      @if (form.controls.rating.invalid && form.controls.rating.touched) {
        <p>Please select a rating.</p>
      }
      <button type="submit" [disabled]="form.invalid">Submit</button>
    </form>
  `,
})
export class RatingFormComponent {
  private fb = inject(FormBuilder);

  form = this.fb.nonNullable.group({
    rating: [0, [Validators.min(1)]],
  });

  submit() {
    this.form.markAllAsTouched();
    if (this.form.invalid) return;
    console.log(this.form.getRawValue());
  }
}
```
