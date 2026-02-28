---
name: angular-component
description: Build Angular 9 components using NgModules, @Input()/@Output(), change detection, and lifecycle hooks.
---

# Angular Components (Angular 9)

Create reusable Angular 9 components declared in NgModules.

## Component Declaration

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent } from './app.component';
import { UserCardComponent } from './user-card/user-card.component';

@NgModule({
  declarations: [AppComponent, UserCardComponent],
  imports: [BrowserModule],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

## @Input() and @Output()

```typescript
import { ChangeDetectionStrategy, Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-user-card',
  template: `
    <article class="user-card" (click)="selectUser()">
      <h2>{{ name }}</h2>
      <p *ngIf="showEmail">{{ email }}</p>
    </article>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserCardComponent {
  @Input() name = '';
  @Input() email = '';
  @Input() showEmail = true;
  @Output() selected = new EventEmitter<string>();

  selectUser(): void {
    this.selected.emit(this.name);
  }
}
```

## Template Patterns

Use Angular 9 template syntax for rendering:

```html
<section *ngIf="users.length; else emptyState">
  <app-user-card
    *ngFor="let user of users"
    [name]="user.name"
    [email]="user.email"
    (selected)="openProfile($event)">
  </app-user-card>
</section>

<ng-template #emptyState>
  <p>No users found.</p>
</ng-template>
```

## Lifecycle Hooks

```typescript
import { Component, OnDestroy, OnInit } from '@angular/core';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-dashboard',
  template: '<p>Dashboard</p>'
})
export class DashboardComponent implements OnInit, OnDestroy {
  private subscription: Subscription = Subscription.EMPTY;

  ngOnInit(): void {
    // initialize data
  }

  ngOnDestroy(): void {
    this.subscription.unsubscribe();
  }
}
```

For detailed component patterns, see [references/component-patterns.md](references/component-patterns.md).

