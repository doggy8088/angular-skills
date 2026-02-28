---
name: angular-component
description: Create Angular 15 components using @Input/@Output (EventEmitter), lifecycle hooks, and template control flow with *ngIf/*ngFor/[ngSwitch]. Use for standalone or NgModule components, host bindings, content projection, and accessible interactive UI.
---

# Angular Component

Create reusable Angular 15 components using decorator-based APIs.

## Component Structure

```typescript
import { CommonModule } from '@angular/common';
import { ChangeDetectionStrategy, Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-user-card',
  standalone: true,
  imports: [CommonModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  host: {
    'class': 'user-card',
    '[class.active]': 'isActive',
    '(click)': 'onCardClick()',
  },
  template: `
    <img [src]="avatarUrl" [alt]="name + ' avatar'" />
    <h2>{{ name }}</h2>
    <p *ngIf="showEmail && email">{{ email }}</p>
  `,
  styles: [`
    :host { display: block; }
    :host.active { border: 2px solid #2563eb; }
  `],
})
export class UserCardComponent {
  @Input() name = '';
  @Input() email: string | null = null;
  @Input() showEmail = true;
  @Input() isActive = false;

  @Output() selected = new EventEmitter<string>();

  get avatarUrl(): string {
    return `https://api.example.com/avatar/${this.name}`;
  }

  onCardClick(): void {
    this.selected.emit(this.name);
  }
}
```

## Inputs and Outputs

Use `@Input()` and `@Output()` for component contracts.

```typescript
import { Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-page-size',
  template: `
    <button type="button" (click)="increase()">+</button>
    <span>{{ size }}</span>
  `,
})
export class PageSizeComponent {
  @Input('initialSize') size = 10;
  @Input() disabled = false;

  @Output() sizeChange = new EventEmitter<number>();
  @Output('change') changed = new EventEmitter<number>();

  increase(): void {
    if (this.disabled) {
      return;
    }
    this.size = this.size + 10;
    this.sizeChange.emit(this.size);
    this.changed.emit(this.size);
  }
}
```

For required data in Angular 15, validate in `ngOnInit` and throw a clear error when missing.

## Host Bindings and Events

Prefer the `host` object for straightforward host attributes and events.

```typescript
import { Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-toggle',
  host: {
    'role': 'switch',
    '[attr.aria-checked]': 'checked',
    '[attr.aria-label]': 'label',
    '[attr.tabindex]': 'disabled ? -1 : 0',
    '[class.disabled]': 'disabled',
    '(click)': 'toggle()',
    '(keydown.enter)': 'toggle()',
    '(keydown.space)': 'onSpace($event)',
  },
  template: `<span class="track"><span class="thumb"></span></span>`,
})
export class ToggleComponent {
  @Input() label = 'Toggle';
  @Input() checked = false;
  @Input() disabled = false;

  @Output() checkedChange = new EventEmitter<boolean>();

  toggle(): void {
    if (!this.disabled) {
      this.checkedChange.emit(!this.checked);
    }
  }

  onSpace(event: KeyboardEvent): void {
    event.preventDefault();
    this.toggle();
  }
}
```

## Content Projection

```typescript
import { Component } from '@angular/core';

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

export class UserDetailsComponent implements OnInit, OnChanges, OnDestroy {
  @Input() userId = '';

  private subscription?: Subscription;

  ngOnInit(): void {
    if (!this.userId) {
      throw new Error('userId input is required.');
    }
    this.subscription = this.loadUser(this.userId);
  }

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['userId'] && !changes['userId'].firstChange) {
      this.subscription?.unsubscribe();
      this.subscription = this.loadUser(this.userId);
    }
  }

  ngOnDestroy(): void {
    this.subscription?.unsubscribe();
  }

  private loadUser(id: string): Subscription {
    // Replace with real data loading logic.
    return new Subscription();
  }
}
```

## Template Control Flow

Use structural directives available in Angular 15.

```html
<!-- Conditional -->
<ng-container *ngIf="isLoading; else loadedBlock">
  <app-spinner></app-spinner>
</ng-container>
<ng-template #loadedBlock>
  <app-content [data]="data"></app-content>
</ng-template>

<!-- Loop -->
<li *ngFor="let item of items; trackBy: trackById">
  {{ item.name }}
</li>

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
<div [class]="cardClasses">Class string</div>

<div [style.color]="textColor">Styled text</div>
<div [style.width.px]="width">Width with unit</div>
```

## Images

`NgOptimizedImage` is available in Angular 15 for better loading defaults.

```typescript
import { NgOptimizedImage } from '@angular/common';
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-hero-image',
  standalone: true,
  imports: [NgOptimizedImage],
  template: `
    <img [ngSrc]="src" width="800" height="450" priority />
  `,
})
export class HeroImageComponent {
  @Input() src = '/assets/hero.jpg';
}
```

## Accessibility Requirements

Components should:
- Meet WCAG AA contrast and keyboard requirements
- Expose semantic roles and ARIA attributes for interactive controls
- Keep visible focus indicators
- Support keyboard activation for custom interactive elements

For detailed patterns, see [references/component-patterns.md](references/component-patterns.md).
