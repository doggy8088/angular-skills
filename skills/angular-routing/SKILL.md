---
name: angular-routing
description: Implement routing in Angular 9 using RouterModule.forRoot/forChild, module lazy loading, ActivatedRoute, and class-based guards/resolvers.
---

# Angular 9 Routing

Configure routing in Angular 9 with `RouterModule.forRoot`, feature `forChild` routes, lazy-loaded modules, and class-based guards/resolvers.

## App Routing Setup

```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { HomeComponent } from './home/home.component';
import { NotFoundComponent } from './not-found/not-found.component';

const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  {
    path: 'admin',
    loadChildren: () =>
      import('./admin/admin.module').then(m => m.AdminModule)
  },
  { path: '**', component: NotFoundComponent }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```

```typescript
// app.module.ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppRoutingModule } from './app-routing.module';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, AppRoutingModule],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

```html
<!-- app.component.html -->
<nav>
  <a routerLink="/home" routerLinkActive="active">Home</a>
  <a routerLink="/admin" routerLinkActive="active">Admin</a>
</nav>

<router-outlet></router-outlet>
```

## Feature Routing with forChild

```typescript
// admin-routing.module.ts
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { AdminLayoutComponent } from './admin-layout.component';
import { AdminDashboardComponent } from './admin-dashboard.component';
import { AdminUsersComponent } from './admin-users.component';

const routes: Routes = [
  {
    path: '',
    component: AdminLayoutComponent,
    children: [
      { path: '', component: AdminDashboardComponent },
      { path: 'users', component: AdminUsersComponent }
    ]
  }
];

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule]
})
export class AdminRoutingModule {}
```

## Route Params and Query Params with ActivatedRoute

```typescript
import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-user-detail',
  template: `
    <h1>User {{ userId }}</h1>
    <p *ngIf="filter">Filter: {{ filter }}</p>
  `
})
export class UserDetailComponent implements OnInit, OnDestroy {
  userId = '';
  filter = '';
  private sub: Subscription = Subscription.EMPTY;

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.sub = this.route.paramMap.subscribe(params => {
      this.userId = params.get('id') || '';
    });

    this.filter = this.route.snapshot.queryParamMap.get('filter') || '';
  }

  ngOnDestroy(): void {
    this.sub.unsubscribe();
  }
}
```

## Class-based Guards

```typescript
import { Injectable } from '@angular/core';
import {
  ActivatedRouteSnapshot,
  CanActivate,
  Router,
  RouterStateSnapshot,
  UrlTree
} from '@angular/router';

@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(private router: Router, private authService: AuthService) {}

  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): boolean | UrlTree {
    if (this.authService.isAuthenticated()) {
      return true;
    }

    return this.router.createUrlTree(['/login'], {
      queryParams: { returnUrl: state.url }
    });
  }
}
```

```typescript
{
  path: 'dashboard',
  component: DashboardComponent,
  canActivate: [AuthGuard]
}
```

## Class-based Resolver

```typescript
import { Injectable } from '@angular/core';
import {
  ActivatedRouteSnapshot,
  Resolve,
  RouterStateSnapshot
} from '@angular/router';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(private userService: UserService) {}

  resolve(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<User> {
    const id = route.paramMap.get('id') as string;
    return this.userService.getUser(id);
  }
}
```

```typescript
{
  path: 'users/:id',
  component: UserDetailComponent,
  resolve: { user: UserResolver }
}
```

```typescript
constructor(private route: ActivatedRoute) {}

ngOnInit(): void {
  this.route.data.subscribe(data => {
    this.user = data.user;
  });
}
```

## Class-based CanDeactivate Guard

```typescript
import { Injectable } from '@angular/core';
import { CanDeactivate } from '@angular/router';

export interface PendingChanges {
  hasUnsavedChanges(): boolean;
}

@Injectable({ providedIn: 'root' })
export class PendingChangesGuard implements CanDeactivate<PendingChanges> {
  canDeactivate(component: PendingChanges): boolean {
    if (component.hasUnsavedChanges()) {
      return window.confirm('You have unsaved changes. Leave anyway?');
    }

    return true;
  }
}
```

## Programmatic Navigation

```typescript
import { Component } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';

@Component({
  selector: 'app-product-actions',
  template: `
    <button (click)="goToProduct(42)">View Product</button>
    <button (click)="goToEdit()">Edit Current Product</button>
  `
})
export class ProductActionsComponent {
  constructor(private router: Router, private route: ActivatedRoute) {}

  goToProduct(id: number): void {
    this.router.navigate(['/products', id], {
      queryParams: { tab: 'details' }
    });
  }

  goToEdit(): void {
    this.router.navigate(['edit'], { relativeTo: this.route });
  }
}
```

## Navigation UI with *ngFor and *ngSwitch

```html
<nav>
  <a
    *ngFor="let tab of tabs"
    [routerLink]="[]"
    [queryParams]="{ tab: tab }"
    routerLinkActive="active">
    {{ tab }}
  </a>
</nav>

<section [ngSwitch]="activeTab">
  <app-profile *ngSwitchCase="'profile'"></app-profile>
  <app-orders *ngSwitchCase="'orders'"></app-orders>
  <p *ngSwitchDefault>Select a tab.</p>
</section>
```

These examples use Angular 9 module-based routing with class guards and resolvers.






