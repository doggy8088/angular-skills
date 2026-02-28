---
name: angular-component
description: Build Angular 10 components using NgModules, @Input/@Output, EventEmitter, OnPush change detection, and lifecycle hooks.
---

# Angular Components (Angular 10)

Create reusable Angular 10 components declared in NgModules.

## Module Registration

```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
import { UserCardComponent } from './user-card.component';

@NgModule({
  declarations: [AppComponent, UserCardComponent],
  imports: [BrowserModule],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

## Inputs and Outputs

```typescript
import { ChangeDetectionStrategy, Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <article class="user-card" (click)="selectUser()">
      <h2>{{ name }}</h2>
      <p *ngIf="showEmail">{{ email }}</p>
    </article>
  `
})
export class UserCardComponent {
  @Input() name = '';
  @Input() email = '';
  @Input() showEmail = false;

  @Output() selected = new EventEmitter<string>();

  selectUser(): void {
    this.selected.emit(this.name);
  }
}
```

## Template Control Flow

Use Angular 10 template syntax:

```html
<div *ngIf="isLoading">Loading...</div>
<ul *ngIf="!isLoading && items.length > 0">
  <li *ngFor="let item of items; trackBy: trackById">{{ item.name }}</li>
</ul>
<div [ngSwitch]="status">
  <p *ngSwitchCase="'active'">Active</p>
  <p *ngSwitchDefault>Unknown</p>
</div>
```

## Host Bindings and Listeners

```typescript
import { Component, HostBinding, HostListener, Input } from '@angular/core';

@Component({
  selector: 'app-toggle',
  template: `<ng-content></ng-content>`
})
export class ToggleComponent {
  @Input() disabled = false;

  @HostBinding('class.disabled')
  get isDisabled(): boolean {
    return this.disabled;
  }

  @HostListener('click', ['$event'])
  onHostClick(event: Event): void {
    if (this.disabled) {
      event.preventDefault();
      event.stopPropagation();
    }
  }
}
```

## Lifecycle Hooks

```typescript
export class DetailComponent implements OnInit, OnChanges, OnDestroy {
  @Input() id = '';

  ngOnInit(): void {}
  ngOnChanges(): void {}
  ngOnDestroy(): void {}
}
```
