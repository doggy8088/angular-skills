---
name: angular-routing
description: Implement routing in Angular 13 applications using AppRoutingModule, RouterModule.forRoot/forChild, ActivatedRoute paramMap/queryParamMap, and class-based guards/resolvers. Use for navigation setup, protected routes, lazy-loaded modules, and route-based data loading in NgModule-based apps.
---

# Angular Routing (Angular 13)

Configure routing in Angular 13 with `AppRoutingModule`, lazy-loaded feature modules, and class-based guards/resolvers.

## Angular 13 Scope

Use this skill when the project is Angular 13 and follows NgModule-era router setup.

**Preferred Angular 13 patterns**
- `AppRoutingModule` with `RouterModule.forRoot(...)`
- Feature routing modules with `RouterModule.forChild(...)`
- `ActivatedRoute.paramMap` and `ActivatedRoute.queryParamMap`
- Class-based guards (`CanActivate`, `CanDeactivate`) and resolvers (`Resolve<T>`)
- Templates with `routerLink`, `router-outlet`, `*ngIf`, and `*ngFor`

**Do not use in this skill**
- `provideRouter()`
- `withComponentInputBinding()`
- signal-based route params or `input()` route bindings
- functional guards/resolvers (`CanActivateFn`, `CanDeactivateFn`, `ResolveFn`)
- standalone-only routing bootstrap patterns

## App Routing Module (`forRoot`)

```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

import { HomeComponent } from './home/home.component';
import { AboutComponent } from './about/about.component';
import { NotFoundComponent } from './shared/not-found.component';
import { AuthGuard } from './core/guards/auth.guard';

const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  {
    path: 'dashboard',
    canActivate: [AuthGuard],
    loadChildren: () =>
      import('./dashboard/dashboard.module').then((m) => m.DashboardModule),
  },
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
  imports: [
    BrowserModule,
    AppRoutingModule,
  ],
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

## Feature Routing Module (`forChild` + Lazy Loading)

```typescript
// dashboard-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

import { DashboardShellComponent } from './dashboard-shell.component';
import { DashboardHomeComponent } from './dashboard-home.component';
import { ReportsComponent } from './reports.component';

const routes: Routes = [
  {
    path: '',
    component: DashboardShellComponent,
    children: [
      { path: '', component: DashboardHomeComponent },
      { path: 'reports', component: ReportsComponent },
    ],
  },
];

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule],
})
export class DashboardRoutingModule {}
```

## Route Params and Query Params (`ActivatedRoute`)

```typescript
// user-detail.component.ts
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, ParamMap } from '@angular/router';
import { Observable } from 'rxjs';
import { map, switchMap } from 'rxjs/operators';
import { User, UsersService } from '../data/users.service';

@Component({
  selector: 'app-user-detail',
  template: `
    <section *ngIf="user$ | async as user; else loading">
      <h1>{{ user.name }}</h1>
      <p>Current page: {{ (page$ | async) || 1 }}</p>
      <ul>
        <li *ngFor="let role of user.roles">{{ role }}</li>
      </ul>
    </section>

    <ng-template #loading>
      <p>Loading user...</p>
    </ng-template>
  `,
})
export class UserDetailComponent implements OnInit {
  user$!: Observable<User>;
  page$!: Observable<number>;

  constructor(
    private route: ActivatedRoute,
    private usersService: UsersService
  ) {}

  ngOnInit(): void {
    this.user$ = this.route.paramMap.pipe(
      map((params: ParamMap) => Number(params.get('id'))),
      switchMap((id) => this.usersService.getUser(id))
    );

    this.page$ = this.route.queryParamMap.pipe(
      map((params: ParamMap) => Number(params.get('page') || 1))
    );
  }
}
```

## Class-Based Guards

```typescript
// auth.guard.ts
import { Injectable } from '@angular/core';
import {
  ActivatedRouteSnapshot,
  CanActivate,
  Router,
  RouterStateSnapshot,
  UrlTree,
} from '@angular/router';
import { AuthService } from '../auth.service';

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

## Class-Based Resolvers

```typescript
// user.resolver.ts
import { Injectable } from '@angular/core';
import { ActivatedRouteSnapshot, Resolve } from '@angular/router';
import { Observable } from 'rxjs';
import { User, UsersService } from '../data/users.service';

@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(private usersService: UsersService) {}

  resolve(route: ActivatedRouteSnapshot): Observable<User> {
    const id = Number(route.paramMap.get('id'));
    return this.usersService.getUser(id);
  }
}
```

```typescript
// route usage
{
  path: 'users/:id',
  component: UserDetailComponent,
  resolve: { user: UserResolver },
}
```

For advanced patterns, see [references/routing-patterns.md](references/routing-patterns.md).
