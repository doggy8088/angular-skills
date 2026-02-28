---
name: angular-component
description: Create Angular 16 standalone components using @Input/@Output, OnPush change detection, host bindings, content projection, and lifecycle hooks. Use for component creation, refactoring, and accessible interactive UI patterns.
---

# Angular Component

Create standalone components compatible with Angular 16. In Angular 16, standalone components must explicitly set `standalone: true`.

## Component Structure

```typescript
import { CommonModule } from '@angular/common';
import {
  ChangeDetectionStrategy,
  Component,
  EventEmitter,
  Input,
  Output,
  booleanAttribute,
} from '@angular/core';

@Component({
  selector: 'app-user-card',
  standalone: true,
  imports: [CommonModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  host: {
    'class': 'user-card',
    '[class.active]': 'isActive',
    '(click)': 'handleClick()',
  },
  template: `
    <img [src]="avatarUrl" [alt]="name + ' avatar'" />
    <h2>{{ name }}</h2>
    <p *ngIf="showEmail">{{ email }}</p>
  `,
  styles: [`
    :host { display: block; }
    :host.active { border: 2px solid blue; }
  `],
})
export class UserCardComponent {
  @Input({ required: true }) name!: string;
  @Input() email = '';
  @Input() showEmail = false;
  @Input({ transform: booleanAttribute }) isActive = false;

  @Output() selected = new EventEmitter<string>();

  get avatarUrl(): string {
    return `https://api.example.com/avatar/${this.name}`;
  }

  handleClick(): void {
    this.selected.emit(this.name);
  }
}
```

## Inputs and Outputs

Use decorator-based APIs in Angular 16:

```typescript
import { Component, EventEmitter, Input, Output, booleanAttribute } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: `
    <button type="button" (click)="decrement()">-</button>
    <span>{{ count }}</span>
    <button type="button" (click)="increment()">+</button>
  `,
})
export class CounterComponent {
  @Input({ required: true }) count!: number;
  @Input('buttonSize') size: 'sm' | 'md' | 'lg' = 'md';
  @Input({ transform: booleanAttribute }) disabled = false;

  @Output() countChange = new EventEmitter<number>();
  @Output('change') changed = new EventEmitter<number>();

  increment(): void {
    if (!this.disabled) {
      const next = this.count + 1;
      this.countChange.emit(next);
      this.changed.emit(next);
    }
  }

  decrement(): void {
    if (!this.disabled) {
      const next = this.count - 1;
      this.countChange.emit(next);
      this.changed.emit(next);
    }
  }
}
```

## Host Bindings

Use the `host` object in component metadata for most host classes, attributes, and listeners.

```typescript
@Component({
  selector: 'app-button',
  standalone: true,
  host: {
    'role': 'button',
    '[class.primary]': 'variant === "primary"',
    '[class.disabled]': 'disabled',
    '[style.--btn-color]': 'color',
    '[attr.aria-disabled]': 'disabled',
    '[attr.tabindex]': 'disabled ? -1 : 0',
    '(click)': 'onClick($event)',
    '(keydown.enter)': 'onClick($event)',
    '(keydown.space)': 'onSpace($event)',
  },
  template: `<ng-content></ng-content>`,
})
export class ButtonComponent {
  @Input() variant: 'primary' | 'secondary' = 'primary';
  @Input({ transform: booleanAttribute }) disabled = false;
  @Input() color = '#007bff';

  @Output() clicked = new EventEmitter<void>();

  onClick(event: Event): void {
    if (!this.disabled) {
      this.clicked.emit();
    } else {
      event.preventDefault();
      event.stopPropagation();
    }
  }

  onSpace(event: KeyboardEvent): void {
    event.preventDefault();
    this.onClick(event);
  }
}
```

## Content Projection

```typescript
@Component({
  selector: 'app-card',
  standalone: true,
  template: `
    <header>
      <ng-content select="[card-header]"></ng-content>
    </header>
    <main>
      <ng-content></ng-content>
    </main>
    <footer>
      <ng-content select="[card-footer]"></ng-content>
    </footer>
  `,
})
export class CardComponent {}

// Usage:
// <app-card>
//   <h2 card-header>Title</h2>
//   <p>Main content</p>
//   <button card-footer>Action</button>
// </app-card>
```

## Lifecycle Hooks

```typescript
import { AfterViewInit, Component, OnDestroy, OnInit } from '@angular/core';
import { Subject, interval, takeUntil } from 'rxjs';

@Component({
  selector: 'app-live-clock',
  standalone: true,
  template: `{{ now | date: 'mediumTime' }}`,
})
export class LiveClockComponent implements OnInit, AfterViewInit, OnDestroy {
  now = new Date();
  private destroy$ = new Subject<void>();

  ngOnInit(): void {
    interval(1000)
      .pipe(takeUntil(this.destroy$))
      .subscribe(() => (this.now = new Date()));
  }

  ngAfterViewInit(): void {
    // View children are available here.
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

## Accessibility Requirements

Components MUST:
- Pass AXE accessibility checks
- Meet WCAG AA standards
- Include proper ARIA attributes for interactive elements
- Support keyboard navigation
- Maintain visible focus indicators

```typescript
@Component({
  selector: 'app-toggle',
  standalone: true,
  host: {
    'role': 'switch',
    '[attr.aria-checked]': 'checked',
    '[attr.aria-label]': 'label',
    'tabindex': '0',
    '(click)': 'toggle()',
    '(keydown.enter)': 'toggle()',
    '(keydown.space)': 'onSpace($event)',
  },
  template: `<span class="toggle-track"><span class="toggle-thumb"></span></span>`,
})
export class ToggleComponent {
  @Input({ required: true }) label!: string;
  @Input({ transform: booleanAttribute }) checked = false;

  @Output() checkedChange = new EventEmitter<boolean>();

  toggle(): void {
    this.checkedChange.emit(!this.checked);
  }

  onSpace(event: KeyboardEvent): void {
    event.preventDefault();
    this.toggle();
  }
}
```

## Template Syntax

Use Angular 16 structural directives (`*ngIf`, `*ngFor`, `[ngSwitch]`) for control flow.

```html
<!-- Conditionals -->
<app-spinner *ngIf="isLoading"></app-spinner>
<app-error *ngIf="!isLoading && error" [message]="error"></app-error>
<app-content *ngIf="!isLoading && !error" [data]="data"></app-content>

<!-- Loops -->
<ng-container *ngIf="items.length; else emptyState">
  <app-item *ngFor="let item of items; trackBy: trackById" [item]="item"></app-item>
</ng-container>
<ng-template #emptyState>
  <p>No items found</p>
</ng-template>

<!-- Switch -->
<ng-container [ngSwitch]="status">
  <span *ngSwitchCase="'pending'">Pending</span>
  <span *ngSwitchCase="'active'">Active</span>
  <span *ngSwitchDefault>Unknown</span>
</ng-container>
```

## Class and Style Bindings

Use direct class/style bindings for simple dynamic styles:

```html
<div [class.active]="isActive">Single class</div>
<div [class]="className">Class string</div>

<div [style.color]="textColor">Styled text</div>
<div [style.width.px]="width">With unit</div>
```

## Images

Use `NgOptimizedImage` for static and template-driven images:

```typescript
import { NgOptimizedImage } from '@angular/common';
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-hero-image',
  standalone: true,
  imports: [NgOptimizedImage],
  template: `
    <img ngSrc="/assets/hero.jpg" width="800" height="600" priority />
    <img [ngSrc]="imageUrl" width="200" height="200" alt="User avatar" />
  `,
})
export class HeroImageComponent {
  @Input({ required: true }) imageUrl!: string;
}
```

For detailed patterns, see [references/component-patterns.md](references/component-patterns.md).
