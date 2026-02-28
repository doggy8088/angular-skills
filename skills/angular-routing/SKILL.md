---
name: angular-routing
description: Implement routing in Angular 8 applications with RouterModule.forRoot/forChild, lazy-loaded feature modules, and class-based guards/resolvers.
---

# Angular Routing (Angular 8 Compatible)

Use module-based routing (`RouterModule`) and class implementations for guards and resolvers.

## 1) Root routing with `RouterModule.forRoot`

```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

import { HomeComponent } from './home/home.component';
import { NotFoundComponent } from './shared/not-found.component';

const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },

  // Angular 8 lazy loading (string syntax)
  { path: 'admin', loadChildren: './admin/admin.module#AdminModule' },

  // Angular 8+ lazy loading (dynamic import syntax)
  { path: 'reports', loadChildren: () => import('./reports/reports.module').then(m => m.ReportsModule) },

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
import { AppRoutingModule } from './app-routing.module';

@NgModule({
  imports: [
    AppRoutingModule
  ]
})
export class AppModule {}
```

## 2) Feature routing module with `forChild`

```typescript
// admin-routing.module.ts
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

import { AdminShellComponent } from './admin-shell.component';
import { AdminUsersComponent } from './admin-users.component';
import { AdminSettingsComponent } from './admin-settings.component';

const routes: Routes = [
  {
    path: '',
    component: AdminShellComponent,
    children: [
      { path: '', redirectTo: 'users', pathMatch: 'full' },
      { path: 'users', component: AdminUsersComponent },
      { path: 'settings', component: AdminSettingsComponent }
    ]
  }
];

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule]
})
export class AdminRoutingModule {}
```

```typescript
// admin.module.ts
import { CommonModule } from '@angular/common';
import { NgModule } from '@angular/core';
import { AdminRoutingModule } from './admin-routing.module';

@NgModule({
  imports: [CommonModule, AdminRoutingModule]
})
export class AdminModule {}
```

## 3) Recipe: class-based guards (`CanActivate`, `CanLoad`, `CanDeactivate`)

```typescript
// auth.guard.ts
import { Injectable } from '@angular/core';
import {
  ActivatedRouteSnapshot,
  CanActivate,
  CanLoad,
  Route,
  Router,
  RouterStateSnapshot,
  UrlSegment
} from '@angular/router';

@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate, CanLoad {
  constructor(private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean {
    if (this.isLoggedIn()) {
      return true;
    }

    this.router.navigate(['/login'], { queryParams: { returnUrl: state.url } });
    return false;
  }

  canLoad(route: Route, segments: UrlSegment[]): boolean {
    if (this.isLoggedIn()) {
      return true;
    }

    this.router.navigate(['/login']);
    return false;
  }

  private isLoggedIn(): boolean {
    return !!localStorage.getItem('token');
  }
}
```

```typescript
// pending-changes.guard.ts
import { Injectable } from '@angular/core';
import { CanDeactivate } from '@angular/router';
import { Observable } from 'rxjs';

export interface CanComponentDeactivate {
  canDeactivate: () => Observable<boolean> | Promise<boolean> | boolean;
}

@Injectable({ providedIn: 'root' })
export class PendingChangesGuard implements CanDeactivate<CanComponentDeactivate> {
  canDeactivate(component: CanComponentDeactivate): Observable<boolean> | Promise<boolean> | boolean {
    return component.canDeactivate ? component.canDeactivate() : true;
  }
}
```

Route usage snippet:

```typescript
{
  path: 'profile/:id/edit',
  component: ProfileEditComponent,
  canActivate: [AuthGuard],
  canDeactivate: [PendingChangesGuard]
},
{
  path: 'admin',
  loadChildren: './admin/admin.module#AdminModule',
  canLoad: [AuthGuard]
}
```

## 4) Recipe: class-based resolver (`Resolve<T>`)

```typescript
// user.resolver.ts
import { Injectable } from '@angular/core';
import {
  ActivatedRouteSnapshot,
  Resolve,
  RouterStateSnapshot
} from '@angular/router';
import { Observable } from 'rxjs';
import { User, UsersService } from './users.service';

@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(private usersService: UsersService) {}

  resolve(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): Observable<User> {
    const id = Number(route.paramMap.get('id'));
    return this.usersService.getUser(id);
  }
}
```

Route + component:

```typescript
{
  path: 'users/:id',
  component: UserDetailComponent,
  canActivate: [AuthGuard],
  resolve: { user: UserResolver }
}
```

```typescript
// user-detail.component.ts
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { User } from './users.service';

@Component({
  selector: 'app-user-detail',
  template: `
    <h1 *ngIf="user">User: {{ user.name }}</h1>
  `
})
export class UserDetailComponent implements OnInit {
  user: User | null = null;

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.route.data.subscribe(data => this.user = data.user);
  }
}
```

## 5) Reading route params and query params with `paramMap` / `queryParamMap`

```typescript
// search.component.ts
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { map } from 'rxjs/operators';

@Component({
  selector: 'app-search',
  template: `
    <p>Query: {{ query }}</p>
    <p>Page: {{ page }}</p>
  `
})
export class SearchComponent implements OnInit {
  query = '';
  page = 1;

  constructor(private route: ActivatedRoute, private router: Router) {}

  ngOnInit(): void {
    this.route.queryParamMap.pipe(
      map(params => params.get('q') || '')
    ).subscribe(q => this.query = q);

    this.route.queryParamMap.pipe(
      map(params => Number(params.get('page') || '1'))
    ).subscribe(p => this.page = p);
  }

  goToPage(page: number): void {
    this.router.navigate([], {
      relativeTo: this.route,
      queryParams: { page: page },
      queryParamsHandling: 'merge'
    });
  }
}
```

```typescript
// profile.component.ts
this.route.paramMap.pipe(
  map(params => Number(params.get('id')))
).subscribe(id => this.loadProfile(id));
```
