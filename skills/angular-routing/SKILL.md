---
name: angular-routing
description: Implement routing in Angular 11 applications with AppRoutingModule, RouterModule.forRoot/forChild, NgModule lazy loading, and class-based guards/resolvers. Use for route configuration, protected routes, nested routes, and route data loading.
---

# Angular Routing (Angular 11)

Configure routing in Angular 11 using `AppRoutingModule`, `RouterModule.forRoot/forChild`, lazy-loaded feature modules, and class-based guards/resolvers.

## Angular 11 Compatibility

Use NgModule-based router setup. Avoid `provideRouter`, functional guards/resolvers, and `loadComponent`-focused patterns from newer Angular versions.

## Basic Setup

```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { HomeComponent } from './home/home.component';
import { AboutComponent } from './about/about.component';
import { NotFoundComponent } from './not-found/not-found.component';

const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: '**', component: NotFoundComponent },
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```

```typescript
// app.module.ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
import { AppRoutingModule } from './app-routing.module';

@NgModule({
  declarations: [AppComponent],
  imports: [BrowserModule, AppRoutingModule],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

```html
<!-- app.component.html -->
<nav>
  <a routerLink="/home" routerLinkActive="active">Home</a>
  <a routerLink="/about" routerLinkActive="active">About</a>
</nav>

<router-outlet></router-outlet>
```

## Lazy Loading (NgModule)

Load feature modules on demand with `loadChildren` and `forChild` routes.

```typescript
// app-routing.module.ts
const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule),
  },
];
```

```typescript
// admin/admin-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { AdminDashboardComponent } from './admin-dashboard.component';
import { AdminUsersComponent } from './admin-users.component';
import { AdminSettingsComponent } from './admin-settings.component';

const routes: Routes = [
  { path: '', component: AdminDashboardComponent },
  { path: 'users', component: AdminUsersComponent },
  { path: 'settings', component: AdminSettingsComponent },
];

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule],
})
export class AdminRoutingModule {}
```

## Route Parameters

### Path Parameters

```typescript
import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-user-detail',
  template: `<h1>User {{ userId }}</h1>`,
})
export class UserDetailComponent implements OnInit, OnDestroy {
  userId: string | null = null;
  private subscription: Subscription;

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.userId = this.route.snapshot.paramMap.get('id');

    this.subscription = this.route.paramMap.subscribe(params => {
      this.userId = params.get('id');
    });
  }

  ngOnDestroy(): void {
    this.subscription.unsubscribe();
  }
}
```

### Query Parameters

```typescript
import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-search',
  template: `Query: {{ query }} | Page: {{ page }}`,
})
export class SearchComponent implements OnInit, OnDestroy {
  query = '';
  page = 1;
  private subscription: Subscription;

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.subscription = this.route.queryParamMap.subscribe(params => {
      this.query = params.get('q') || '';
      this.page = +(params.get('page') || 1);
    });
  }

  ngOnDestroy(): void {
    this.subscription.unsubscribe();
  }
}
```

## Class-Based Guards

### Auth Guard (`CanActivate`)

```typescript
// guards/auth.guard.ts
import { Injectable } from '@angular/core';
import { ActivatedRouteSnapshot, CanActivate, Router, RouterStateSnapshot, UrlTree } from '@angular/router';

@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean | UrlTree {
    if (this.authService.isAuthenticated()) {
      return true;
    }

    return this.router.createUrlTree(['/login'], {
      queryParams: { returnUrl: state.url },
    });
  }
}

// Usage in routes
{ path: 'dashboard', component: DashboardComponent, canActivate: [AuthGuard] }
```

### Role Guard with Route Data

```typescript
import { Injectable } from '@angular/core';
import { ActivatedRouteSnapshot, CanActivate, Router } from '@angular/router';

@Injectable({ providedIn: 'root' })
export class RoleGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot): boolean {
    const allowedRoles = (route.data.roles as string[]) || [];
    const userRole = this.authService.currentUserRole();

    if (userRole && allowedRoles.indexOf(userRole) > -1) {
      return true;
    }

    this.router.navigate(['/unauthorized']);
    return false;
  }
}

// Usage
{
  path: 'admin',
  component: AdminComponent,
  canActivate: [AuthGuard, RoleGuard],
  data: { roles: ['admin', 'superadmin'] },
}
```

### CanDeactivate Guard

```typescript
import { Injectable } from '@angular/core';
import { CanDeactivate } from '@angular/router';

export interface CanComponentDeactivate {
  canDeactivate: () => boolean;
}

@Injectable({ providedIn: 'root' })
export class UnsavedChangesGuard implements CanDeactivate<CanComponentDeactivate> {
  canDeactivate(component: CanComponentDeactivate): boolean {
    if (component.canDeactivate()) {
      return true;
    }

    return confirm('You have unsaved changes. Leave anyway?');
  }
}

// Route usage
{
  path: 'edit/:id',
  component: EditComponent,
  canDeactivate: [UnsavedChangesGuard],
}
```

## Class-Based Resolvers

Pre-fetch data before route activation.

```typescript
// resolvers/user.resolver.ts
import { Injectable } from '@angular/core';
import { ActivatedRouteSnapshot, Resolve } from '@angular/router';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(private userService: UserService) {}

  resolve(route: ActivatedRouteSnapshot): Observable<User> {
    const id = route.paramMap.get('id');
    return this.userService.getById(id);
  }
}

// Route config
{
  path: 'users/:id',
  component: UserDetailComponent,
  resolve: { user: UserResolver },
}
```

```typescript
// component access
constructor(private route: ActivatedRoute) {}

ngOnInit(): void {
  const user = this.route.snapshot.data.user as User;
}
```

## Nested Routes

```typescript
const routes: Routes = [
  {
    path: 'products',
    component: ProductsLayoutComponent,
    children: [
      { path: '', component: ProductListComponent },
      { path: ':id', component: ProductDetailComponent },
      { path: ':id/edit', component: ProductEditComponent },
    ],
  },
];
```

```html
<!-- products-layout.component.html -->
<h1>Products</h1>
<router-outlet></router-outlet>
```

## Programmatic Navigation

```typescript
import { Component } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';

@Component({
  selector: 'app-product',
  template: `...`,
})
export class ProductComponent {
  constructor(private router: Router, private route: ActivatedRoute) {}

  goToProducts(): void {
    this.router.navigate(['/products']);
  }

  goToProduct(id: string): void {
    this.router.navigate(['/products', id]);
  }

  search(query: string): void {
    this.router.navigate(['/search'], {
      queryParams: { q: query, page: 1 },
    });
  }

  goToEdit(): void {
    this.router.navigate(['edit'], { relativeTo: this.route });
  }

  replaceUrl(): void {
    this.router.navigate(['/new-page'], { replaceUrl: true });
  }
}
```

## Route Data

```typescript
// Static route data
{
  path: 'admin',
  component: AdminComponent,
  data: {
    title: 'Admin Dashboard',
    roles: ['admin'],
  },
}
```

```typescript
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-admin',
  template: `<h1>{{ title }}</h1>`,
})
export class AdminComponent implements OnInit {
  title = '';

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.title = this.route.snapshot.data.title;

    this.route.data.subscribe(data => {
      this.title = data.title;
    });
  }
}
```

## Router Events

```typescript
import { Component, OnDestroy, OnInit } from '@angular/core';
import { NavigationEnd, NavigationStart, Router } from '@angular/router';
import { Subscription } from 'rxjs';
import { filter } from 'rxjs/operators';

@Component({
  selector: 'app-main',
  template: `<div *ngIf="isNavigating">Loading...</div>`,
})
export class AppMainComponent implements OnInit, OnDestroy {
  isNavigating = false;
  private subscription: Subscription;

  constructor(private router: Router) {}

  ngOnInit(): void {
    this.subscription = this.router.events
      .pipe(filter(event => event instanceof NavigationStart || event instanceof NavigationEnd))
      .subscribe(event => {
        this.isNavigating = event instanceof NavigationStart;
      });
  }

  ngOnDestroy(): void {
    this.subscription.unsubscribe();
  }
}
```
