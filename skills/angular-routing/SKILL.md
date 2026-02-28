---
name: angular-routing
description: Implement routing in Angular 12 using AppRoutingModule, RouterModule.forRoot, lazy-loaded feature modules, and class-based guards/resolvers. Use for route configuration, protected navigation, route data preloading, and parameter handling with ActivatedRoute.
---

# Angular Routing (Angular 12)

Use NgModule-based routing with `RouterModule.forRoot()` and class-based route services.

## Basic Setup

```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

import { HomeComponent } from './home/home.component';
import { AboutComponent } from './about/about.component';
import { NotFoundComponent } from './not-found/not-found.component';

const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },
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
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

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

## Lazy Loading (Feature Module)

```typescript
const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  {
    path: 'admin',
    loadChildren: () =>
      import('./admin/admin.module').then((m) => m.AdminModule),
  },
];
```

```typescript
// admin/admin-routing.module.ts
const routes: Routes = [
  { path: '', component: AdminDashboardComponent },
  { path: 'users', component: AdminUsersComponent },
];
```

## Route Parameters and Query Parameters

```typescript
import { Component, OnDestroy, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { Subject } from 'rxjs';
import { map, takeUntil } from 'rxjs/operators';

@Component({
  selector: 'app-user-detail',
  template: `
    <h1>User {{ userId }}</h1>
    <p>Filter: {{ filter }}</p>
  `,
})
export class UserDetailComponent implements OnInit, OnDestroy {
  userId = '';
  filter = '';
  private destroy$ = new Subject<void>();

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.route.paramMap
      .pipe(
        map((params) => params.get('id') || ''),
        takeUntil(this.destroy$)
      )
      .subscribe((id) => (this.userId = id));

    this.route.queryParamMap
      .pipe(
        map((params) => params.get('filter') || ''),
        takeUntil(this.destroy$)
      )
      .subscribe((filter) => (this.filter = filter));
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

## Class-based Guards

### CanActivate Guard

```typescript
import { Injectable } from '@angular/core';
import {
  ActivatedRouteSnapshot,
  CanActivate,
  Router,
  RouterStateSnapshot,
  UrlTree,
} from '@angular/router';

@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): boolean | UrlTree {
    if (this.authService.isAuthenticated()) {
      return true;
    }

    return this.router.createUrlTree(['/login'], {
      queryParams: { returnUrl: state.url },
    });
  }
}
```

### CanDeactivate Guard

```typescript
import { Injectable } from '@angular/core';
import { CanDeactivate } from '@angular/router';

export interface HasUnsavedChanges {
  hasUnsavedChanges(): boolean;
}

@Injectable({ providedIn: 'root' })
export class UnsavedChangesGuard implements CanDeactivate<HasUnsavedChanges> {
  canDeactivate(component: HasUnsavedChanges): boolean {
    if (!component.hasUnsavedChanges()) {
      return true;
    }
    return confirm('You have unsaved changes. Leave this page?');
  }
}
```

## Class-based Resolver

```typescript
import { Injectable } from '@angular/core';
import { ActivatedRouteSnapshot, Resolve, Router } from '@angular/router';
import { EMPTY, Observable } from 'rxjs';
import { catchError } from 'rxjs/operators';

@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(private usersService: UsersService, private router: Router) {}

  resolve(route: ActivatedRouteSnapshot): Observable<User> {
    const id = route.paramMap.get('id') || '';
    return this.usersService.getById(id).pipe(
      catchError(() => {
        this.router.navigate(['/not-found']);
        return EMPTY;
      })
    );
  }
}
```

```typescript
const routes: Routes = [
  {
    path: 'users/:id',
    component: UserDetailComponent,
    canActivate: [AuthGuard],
    resolve: { user: UserResolver },
  },
];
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
<h1>Products</h1>
<router-outlet></router-outlet>
```

## Programmatic Navigation

```typescript
import { Component } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';

@Component({ selector: 'app-product-actions', template: '' })
export class ProductActionsComponent {
  constructor(private router: Router, private route: ActivatedRoute) {}

  goToProducts(): void {
    this.router.navigate(['/products']);
  }

  goToProduct(id: string): void {
    this.router.navigate(['/products', id]);
  }

  search(query: string): void {
    this.router.navigate(['/search'], { queryParams: { q: query, page: 1 } });
  }

  goToEdit(): void {
    this.router.navigate(['edit'], { relativeTo: this.route });
  }
}
```

For Angular 12 details, see [Router Guide](https://v12.angular.io/guide/router).

