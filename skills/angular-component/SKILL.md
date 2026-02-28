---
name: angular-component
description: Create Angular 11 components using NgModule architecture and established component APIs. Use for building UI components with @Input/@Output, OnPush change detection, host bindings, content projection, and lifecycle hooks.
---

# Angular Component

Create components for Angular 11 projects. Assume an NgModule-based application (not standalone by default).

## Component + NgModule Structure

```typescript
import { CommonModule } from '@angular/common';
import { ChangeDetectionStrategy, Component, EventEmitter, Input, NgModule, Output } from '@angular/core';

@Component({
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <article class="user-card" [class.active]="isActive" (click)="onSelect()">
      <img [src]="avatarUrl" [alt]="name + ' avatar'" />
      <h2>{{ name }}</h2>
      <p *ngIf="showEmail && email">{{ email }}</p>
    </article>
  `,
  styles: [`
    :host { display: block; }
    .user-card.active { border: 2px solid #1976d2; }
  `],
})
export class UserCardComponent {
  @Input() name = '';
  @Input() email: string | null = null;
  @Input() showEmail = false;
  @Input() isActive = false;

  @Output() selected = new EventEmitter<string>();

  get avatarUrl(): string {
    return 'https://api.example.com/avatar/' + this.name;
  }

  onSelect(): void {
    this.selected.emit(this.name);
  }
}

@NgModule({
  declarations: [UserCardComponent],
  imports: [CommonModule],
  exports: [UserCardComponent],
})
export class UserCardModule {}
```

## Inputs and Outputs

```typescript
@Input() count = 0;
@Input() label?: string;
@Input('buttonSize') size: 'small' | 'medium' | 'large' = 'medium';

@Output() clicked = new EventEmitter<void>();
@Output('change') valueChange = new EventEmitter<number>();

this.clicked.emit();
this.valueChange.emit(42);
```

## Host Bindings and Event Listeners

Use `@HostBinding` and `@HostListener` for host state and host events:

```typescript
import { Component, HostBinding, HostListener, Input } from '@angular/core';

@Component({
  selector: 'app-button',
  template: `<ng-content></ng-content>`,
})
export class ButtonComponent {
  @Input() variant: 'primary' | 'secondary' = 'primary';
  @Input() disabled = false;

  @HostBinding('attr.role') role = 'button';

  @HostBinding('attr.tabindex')
  get tabIndex(): number {
    return this.disabled ? -1 : 0;
  }

  @HostBinding('class.btn-primary')
  get isPrimary(): boolean {
    return this.variant === 'primary';
  }

  @HostBinding('class.disabled')
  get isDisabled(): boolean {
    return this.disabled;
  }

  @HostListener('click', ['$event'])
  @HostListener('keydown.enter', ['$event'])
  @HostListener('keydown.space', ['$event'])
  onActivate(event: Event): void {
    if (this.disabled) {
      event.preventDefault();
      event.stopPropagation();
    }
  }
}
```

## Content Projection

```typescript
@Component({
  selector: 'app-card',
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
import { AfterViewInit, OnChanges, OnDestroy, OnInit, SimpleChanges } from '@angular/core';

export class MyComponent implements OnInit, OnChanges, AfterViewInit, OnDestroy {
  ngOnChanges(changes: SimpleChanges): void {
    // Respond to @Input changes
  }

  ngOnInit(): void {
    // Initialize component data
  }

  ngAfterViewInit(): void {
    // Access rendered child views
  }

  ngOnDestroy(): void {
    // Clean up subscriptions/timers/listeners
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
  host: {
    'role': 'switch',
    '[attr.aria-checked]': 'checked',
    '[attr.aria-label]': 'label',
    'tabindex': '0',
    '(click)': 'toggle()',
    '(keydown.enter)': 'toggle()',
    '(keydown.space)': 'toggle(); $event.preventDefault()',
  },
  template: `<span class="toggle-track"><span class="toggle-thumb"></span></span>`,
})
export class ToggleComponent {
  @Input() label = 'Toggle';
  @Input() checked = false;
  @Output() checkedChange = new EventEmitter<boolean>();

  toggle(): void {
    this.checked = !this.checked;
    this.checkedChange.emit(this.checked);
  }
}
```

## Template Syntax

Use Angular 11 structural directives for control flow:

```html
<!-- Conditionals -->
<div *ngIf="isLoading">Loading...</div>
<app-error *ngIf="!isLoading && error" [message]="error"></app-error>
<app-content *ngIf="!isLoading && !error" [data]="data"></app-content>

<!-- Loops -->
<app-item *ngFor="let item of items; trackBy: trackById" [item]="item"></app-item>
<p *ngIf="items.length === 0">No items found</p>

<!-- Switch -->
<div [ngSwitch]="status">
  <span *ngSwitchCase="'pending'">Pending</span>
  <span *ngSwitchCase="'active'">Active</span>
  <span *ngSwitchDefault>Unknown</span>
</div>
```

## Class and Style Bindings

Use direct bindings or `ngClass`/`ngStyle` as needed:

```html
<!-- Class bindings -->
<div [class.active]="isActive">Single class</div>
<div [ngClass]="{ active: isActive, disabled: isDisabled }">Multiple classes</div>

<!-- Style bindings -->
<div [style.color]="textColor">Styled text</div>
<div [ngStyle]="{ 'width.px': width, 'font-size.px': fontSize }">Styled block</div>
```

## Images

Use standard image attributes in Angular 11:

```html
<img src="/assets/hero.jpg" width="800" height="600" alt="Hero banner" loading="lazy" />
<img [src]="imageUrl" width="200" height="200" [alt]="imageAlt" loading="lazy" />
```
