---
name: angular-component
description: Create Angular 12 components with NgModules, @Input/@Output, constructor DI, and template syntax using *ngIf/*ngFor/*ngSwitch.
---

# Angular Component

Create reusable components for Angular 12 applications built with NgModules.

## Component Structure

```typescript
import { ChangeDetectionStrategy, Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <article class="user-card" [class.active]="isActive" (click)="selectUser()">
      <img [src]="avatarUrl" [alt]="name + ' avatar'" />
      <h2>{{ name }}</h2>
      <p *ngIf="showEmail && email">{{ email }}</p>
    </article>
  `,
  styles: [`
    .user-card { display: block; cursor: pointer; }
    .user-card.active { border: 2px solid #1976d2; }
  `],
})
export class UserCardComponent {
  @Input() name = '';
  @Input() email = '';
  @Input() showEmail = true;
  @Input() isActive = false;

  @Output() selected = new EventEmitter<string>();

  get avatarUrl(): string {
    return `https://api.example.com/avatar/${this.name}`;
  }

  selectUser(): void {
    this.selected.emit(this.name);
  }
}
```

## Module Registration

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { UserCardComponent } from './user-card.component';

@NgModule({
  declarations: [UserCardComponent],
  imports: [CommonModule],
  exports: [UserCardComponent],
})
export class UserCardModule {}
```

## Inputs

```typescript
@Input() name = '';                                // default value
@Input() count = 0;                                // number input
@Input('buttonSize') size: 'sm' | 'md' = 'md';    // alias

private _disabled = false;
@Input()
set disabled(value: boolean | string) {
  this._disabled = value !== false && value !== 'false';
}
get disabled(): boolean {
  return this._disabled;
}
```

## Outputs

```typescript
import { EventEmitter, Output } from '@angular/core';

@Output() clicked = new EventEmitter<void>();
@Output() selected = new EventEmitter<Item>();
@Output('change') valueChange = new EventEmitter<number>();

onClick(item: Item): void {
  this.clicked.emit();
  this.selected.emit(item);
  this.valueChange.emit(item.id);
}
```

## Host Bindings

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
  @HostBinding('class.btn') baseClass = true;
  @HostBinding('class.btn-primary') get isPrimary(): boolean { return this.variant === 'primary'; }
  @HostBinding('class.disabled') get isDisabled(): boolean { return this.disabled; }
  @HostBinding('attr.tabindex') get tabIndex(): number { return this.disabled ? -1 : 0; }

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
    <header><ng-content select="[card-header]"></ng-content></header>
    <main><ng-content></ng-content></main>
    <footer><ng-content select="[card-footer]"></ng-content></footer>
  `,
})
export class CardComponent {}
```

## Lifecycle Hooks

```typescript
import { Input, OnChanges, OnDestroy, OnInit, SimpleChanges } from '@angular/core';
import { Subscription } from 'rxjs';

export class UserListComponent implements OnInit, OnChanges, OnDestroy {
  @Input() filter = '';
  private sub = new Subscription();

  ngOnInit(): void {
    // start streams, initial API calls
  }

  ngOnChanges(changes: SimpleChanges): void {
    if (changes.filter) {
      // react to input changes
    }
  }

  ngOnDestroy(): void {
    this.sub.unsubscribe();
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
  template: `
    <button
      type="button"
      role="switch"
      [attr.aria-checked]="checked"
      [attr.aria-label]="label"
      (click)="toggle()">
      {{ checked ? 'On' : 'Off' }}
    </button>
  `,
})
export class ToggleComponent {
  @Input() label = 'Toggle';
  @Input() checked = false;
  @Output() checkedChange = new EventEmitter<boolean>();

  toggle(): void {
    this.checkedChange.emit(!this.checked);
  }
}
```

## Template Syntax

Use Angular 12 structural directives for control flow.

```html
<!-- Conditionals -->
<app-spinner *ngIf="isLoading"></app-spinner>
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

```html
<div [class.active]="isActive">Single class</div>
<div [ngClass]="{ active: isActive, warning: hasWarning }">Multiple classes</div>

<div [style.color]="textColor">Styled text</div>
<div [style.width.px]="width">With unit</div>
<div [ngStyle]="{ 'font-weight': isBold ? '600' : '400' }">Dynamic style map</div>
```

## Images

Use standard image best practices: set width/height, lazy loading, and descriptive alt text.

```html
<img src="/assets/hero.jpg" width="800" height="600" alt="Hero banner" loading="lazy" />
<img [src]="userAvatarUrl" width="200" height="200" [alt]="userName + ' avatar'" loading="lazy" />
```

For Angular 12 details, see [Component Interaction](https://v12.angular.io/guide/component-interaction) and [Architecture](https://v12.angular.io/guide/architecture).
