---
name: angular-component
description: Create Angular 13 components with NgModule architecture and stable APIs. Use @Input/@Output EventEmitter, *ngIf/*ngFor/*ngSwitch templates, and module declarations/exports.
---

# Angular Component

**Angular 13 scope:** Use NgModule-based architecture and stable Angular 13 APIs only. Components must be declared in an `NgModule` and shared through `exports`.

## Canonical Component Pattern (@Input/@Output)

```typescript
import { ChangeDetectionStrategy, Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <article class="user-card" (click)="onSelect()">
      <h2>{{ name }}</h2>
      <p *ngIf="showEmail">{{ email }}</p>
    </article>
  `,
})
export class UserCardComponent {
  @Input() name = '';
  @Input() email = '';
  @Input() showEmail = false;

  @Output() selected = new EventEmitter<string>();

  onSelect(): void {
    this.selected.emit(this.name);
  }
}
```

## Template Control Flow (Angular 13)

Use structural directives in templates: `*ngIf`, `*ngFor`, and `*ngSwitch`.

```html
<section *ngIf="!isLoading; else loadingTpl">
  <ul *ngIf="items.length; else emptyTpl">
    <li *ngFor="let item of items; trackBy: trackById">
      {{ item.name }}
    </li>
  </ul>
</section>

<ng-template #loadingTpl>Loading...</ng-template>
<ng-template #emptyTpl>No items found.</ng-template>

<div [ngSwitch]="status">
  <p *ngSwitchCase="'active'">Active</p>
  <p *ngSwitchCase="'paused'">Paused</p>
  <p *ngSwitchDefault>Unknown</p>
</div>
```

## NgModule Declarations and Exports

```typescript
import { CommonModule } from '@angular/common';
import { NgModule } from '@angular/core';
import { UserCardComponent } from './user-card.component';

@NgModule({
  declarations: [UserCardComponent],
  imports: [CommonModule],
  exports: [UserCardComponent],
})
export class SharedComponentsModule {}
```

## Lifecycle Hooks

```typescript
import { Component, OnDestroy, OnInit } from '@angular/core';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-dashboard',
  template: `...`,
})
export class DashboardComponent implements OnInit, OnDestroy {
  private subscription = new Subscription();

  ngOnInit(): void {
    // initialization logic
  }

  ngOnDestroy(): void {
    this.subscription.unsubscribe();
  }
}
```

## Accessibility Requirements

Components SHOULD:
- Pass AXE accessibility checks
- Meet WCAG AA standards
- Include proper ARIA attributes for interactive elements
- Support keyboard navigation
- Maintain visible focus indicators

## Do not use in Angular 13

- Standalone-by-default patterns (`standalone: true`, `bootstrapApplication`, `importProvidersFrom`)
- Native control flow blocks (`@if`, `@for`, `@switch`)
- Signal APIs (`input()`, `output()`, `computed()`, `effect()`, `signal()`)
- `hostDirectives`
- `afterNextRender` / `afterRender`

For detailed patterns, see [references/component-patterns.md](references/component-patterns.md).
