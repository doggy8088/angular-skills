# Angular Custom Form Controls (Angular 19 Baseline)

## Table of Contents
- [ControlValueAccessor (Angular 19 Default)](#controlvalueaccessor-angular-19-default)
- [Using Custom Controls in Reactive Forms](#using-custom-controls-in-reactive-forms)
- [Compatibility Note: FormValueControl](#compatibility-note-formvaluecontrol)

## ControlValueAccessor (Angular 19 Default)

Use `ControlValueAccessor` to integrate custom components with Angular 19 Reactive Forms.

```typescript
import { Component, forwardRef } from '@angular/core';
import { ControlValueAccessor, NG_VALUE_ACCESSOR } from '@angular/forms';

@Component({
  selector: 'app-rating',
  template: `
    <div class="star-rating">
      @for (star of stars; track star) {
        <button type="button" [disabled]="disabled" (click)="rate(star)">
          {{ star <= value ? '★' : '☆' }}
        </button>
      }
    </div>
  `,
  providers: [
    {
      provide: NG_VALUE_ACCESSOR,
      useExisting: forwardRef(() => RatingComponent),
      multi: true,
    },
  ],
})
export class RatingComponent implements ControlValueAccessor {
  value = 0;
  disabled = false;
  readonly stars = [1, 2, 3, 4, 5];

  private onChange: (value: number) => void = () => {};
  private onTouched: () => void = () => {};

  writeValue(value: number | null): void {
    this.value = value ?? 0;
  }

  registerOnChange(fn: (value: number) => void): void {
    this.onChange = fn;
  }

  registerOnTouched(fn: () => void): void {
    this.onTouched = fn;
  }

  setDisabledState(isDisabled: boolean): void {
    this.disabled = isDisabled;
  }

  rate(star: number): void {
    if (this.disabled) return;
    this.value = star;
    this.onChange(this.value);
    this.onTouched();
  }
}
```

## Using Custom Controls in Reactive Forms

```typescript
import { Component, inject } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-product-review',
  imports: [ReactiveFormsModule, RatingComponent],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <app-rating formControlName="rating"></app-rating>

      @if (form.controls.rating.touched && form.controls.rating.hasError('min')) {
        <p>Rating must be at least 1.</p>
      }

      <button type="submit" [disabled]="form.invalid">Submit</button>
    </form>
  `,
})
export class ProductReviewComponent {
  private fb = inject(NonNullableFormBuilder);

  readonly form = this.fb.group({
    rating: [0, [Validators.min(1)]],
  });

  submit(): void {
    if (this.form.invalid) {
      this.form.markAllAsTouched();
      return;
    }

    console.log(this.form.getRawValue());
  }
}
```

## Compatibility Note: FormValueControl

`FormValueControl` belongs to Signal Forms (`@angular/forms/signals`) and is not the Angular 19 default.
If referenced, treat it as an Angular 21+ experimental compatibility option rather than baseline guidance.
