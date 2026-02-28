---
name: angular-component
description: Build Angular 8 components with NgModules, @Input/@Output EventEmitter patterns, constructor DI, and template control flow using *ngIf, *ngFor, and [ngSwitch].
---

# Angular Component (Angular 8)

Build class-based components declared in NgModules. Keep component APIs explicit with `@Input()` and `@Output()`.

## Component + NgModule Baseline

```typescript
import { NgModule, Component, Input, Output, EventEmitter, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { UserBadgeService } from './user-badge.service';

@Component({
  selector: 'app-user-card',
  templateUrl: './user-card.component.html',
  styleUrls: ['./user-card.component.css'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserCardComponent {
  @Input() name: string;
  @Input() email: string;
  @Input() isActive = false;

  @Output() selected = new EventEmitter<string>();

  constructor(private userBadgeService: UserBadgeService) {}

  get avatarUrl(): string {
    return this.userBadgeService.getAvatarUrl(this.name);
  }

  onCardClick(): void {
    this.selected.emit(this.name);
  }
}

@NgModule({
  declarations: [UserCardComponent],
  imports: [CommonModule],
  exports: [UserCardComponent]
})
export class UserCardModule {}
```

```html
<!-- user-card.component.html -->
<div class="user-card" [class.active]="isActive" (click)="onCardClick()">
  <img [src]="avatarUrl" [alt]="name + ' avatar'">
  <h2>{{ name }}</h2>
  <p *ngIf="email">{{ email }}</p>
</div>
```

## Inputs and Outputs

Use decorator-based inputs and outputs for parent-child communication.

```typescript
@Component({
  selector: 'app-counter',
  template: `
    <button type="button" (click)="decrement()">-</button>
    <span>{{ value }}</span>
    <button type="button" (click)="increment()">+</button>
  `
})
export class CounterComponent {
  @Input() value = 0;
  @Input('stepSize') step = 1;

  @Output() valueChange = new EventEmitter<number>();

  increment(): void {
    this.valueChange.emit(this.value + this.step);
  }

  decrement(): void {
    this.valueChange.emit(this.value - this.step);
  }
}
```

## Template Control Flow

Use structural directives from `CommonModule`.

```html
<app-spinner *ngIf="isLoading"></app-spinner>

<ul *ngIf="!isLoading && items.length; else emptyState">
  <li *ngFor="let item of items; trackBy: trackById">
    {{ item.name }}
  </li>
</ul>

<ng-template #emptyState>
  <p>No items found.</p>
</ng-template>

<div [ngSwitch]="status">
  <span *ngSwitchCase="'pending'">Pending</span>
  <span *ngSwitchCase="'active'">Active</span>
  <span *ngSwitchDefault>Unknown</span>
</div>
```

```typescript
trackById(index: number, item: { id: number }): number {
  return item.id;
}
```

## Constructor DI and Lifecycle

Use constructor injection for services and lifecycle hooks for setup/cleanup.

```typescript
import { Component, OnInit, OnDestroy, ChangeDetectionStrategy } from '@angular/core';
import { Subject } from 'rxjs';
import { takeUntil } from 'rxjs/operators';
import { UserService } from './user.service';

@Component({
  selector: 'app-dashboard',
  template: `<app-user-card *ngFor="let user of users" [name]="user.name"></app-user-card>`,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class DashboardComponent implements OnInit, OnDestroy {
  users: Array<{ name: string }> = [];
  private destroy$ = new Subject<void>();

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.userService
      .getUsers()
      .pipe(takeUntil(this.destroy$))
      .subscribe(users => (this.users = users));
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

## Content Projection

```typescript
@Component({
  selector: 'app-card',
  template: `
    <header class="card-header">
      <ng-content select="[card-header]"></ng-content>
    </header>

    <section class="card-body">
      <ng-content></ng-content>
    </section>

    <footer class="card-footer">
      <ng-content select="[card-footer]"></ng-content>
    </footer>
  `
})
export class CardComponent {}
```

## Accessibility Checklist

Components should:
- expose semantic HTML and ARIA labels for interactive UI,
- support keyboard actions (`Enter`, `Space`, `Tab`) where relevant,
- show visible focus styles,
- keep button/link behavior consistent for screen readers.

For deeper patterns, see [references/component-patterns.md](references/component-patterns.md).
