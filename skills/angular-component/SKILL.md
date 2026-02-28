---
name: angular-component
description: Build Angular 14 components with NgModule-compatible structure, @Input/@Output APIs, and template control flow using *ngIf/*ngFor/*ngSwitch.
---

# Angular 14 Components

This skill explicitly targets **Angular 14**.

Use class-based component APIs and NgModule-compatible setup:
- Use `@Input()` and `@Output()` with `EventEmitter`.
- Use `*ngIf`, `*ngFor`, and `*ngSwitch` for template control flow.
- Keep components focused and move shared UI to reusable child components.

## Component Example

```typescript
import { ChangeDetectionStrategy, Component, EventEmitter, Input, Output } from '@angular/core';

export interface User {
  id: number;
  name: string;
  email?: string;
  status: 'active' | 'pending' | 'disabled';
}

@Component({
  selector: 'app-user-card',
  templateUrl: './user-card.component.html',
  styleUrls: ['./user-card.component.css'],
  changeDetection: ChangeDetectionStrategy.OnPush,
})
export class UserCardComponent {
  @Input() user!: User;
  @Input() showEmail = true;

  @Output() selectUser = new EventEmitter<number>();

  onSelect(): void {
    this.selectUser.emit(this.user.id);
  }
}
```

```html
<article class="user-card" (click)="onSelect()">
  <h3>{{ user.name }}</h3>

  <p *ngIf="showEmail && user.email">{{ user.email }}</p>

  <ul>
    <li *ngFor="let tag of ['profile', 'account', 'activity']">{{ tag }}</li>
  </ul>

  <ng-container [ngSwitch]="user.status">
    <span *ngSwitchCase="'active'" class="badge badge-success">Active</span>
    <span *ngSwitchCase="'pending'" class="badge badge-warning">Pending</span>
    <span *ngSwitchDefault class="badge badge-muted">Disabled</span>
  </ng-container>
</article>
```

## Parent Integration Example

```html
<app-user-card
  [user]="user"
  [showEmail]="true"
  (selectUser)="openUser($event)">
</app-user-card>
```

```typescript
openUser(userId: number): void {
  this.router.navigate(['/users', userId]);
}
```

## NgModule Setup (Angular 14-safe)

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
