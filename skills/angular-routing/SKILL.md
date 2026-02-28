---
name: angular-routing
description: Implement routing in Angular 16+ applications with lazy loading, functional guards, resolvers, and route/query parameter handling. Use for navigation setup, protected routes, and route-based data loading.
---

# Angular Routing

Configure routing in Angular 16+ with lazy loading, functional guards, and `ActivatedRoute` patterns.

## Basic Setup

```typescript
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: '**', component: NotFoundComponent },
];

// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes)],
};

// app.component.ts
import { Component } from '@angular/core';
import { RouterLink, RouterLinkActive, RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  template: `
    <nav>
      <a routerLink="/home" routerLinkActive="active">Home</a>
      <a routerLink="/about" routerLinkActive="active">About</a>
    </nav>
    <router-outlet></router-outlet>
  `,
})
export class AppComponent {}
```

## Lazy Loading

Load feature areas on demand:

```typescript
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },

  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.routes').then(m => m.adminRoutes),
  },

  {
    path: 'settings',
    loadComponent: () => import('./settings/settings.component').then(m => m.SettingsComponent),
  },
];

// admin/admin.routes.ts
export const adminRoutes: Routes = [
  { path: '', component: AdminDashboardComponent },
  { path: 'users', component: AdminUsersComponent },
  { path: 'settings', component: AdminSettingsComponent },
];
```

## Route Parameters

### Using ActivatedRoute (recommended)

```typescript
import { Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { map } from 'rxjs';

@Component({
  selector: 'app-user-detail',
  standalone: true,
  template: `
    <h1>User {{ (id$ | async) ?? 'unknown' }}</h1>
    <p>Query: {{ (query$ | async) ?? '-' }}</p>
  `,
})
export class UserDetailComponent {
  private route = inject(ActivatedRoute);

  readonly id$ = this.route.paramMap.pipe(
    map(params => params.get('id') ?? '')
  );

  readonly query$ = this.route.queryParamMap.pipe(
    map(params => params.get('q') ?? '')
  );
}
```

### Optional: withComponentInputBinding

`withComponentInputBinding()` is valid in Angular 16 and binds params/query/data to standard `@Input()` properties.

```typescript
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes, withComponentInputBinding())],
};

// route
{ path: 'users/:id', component: UserDetailInputComponent, data: { mode: 'details' } }

// component
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-user-detail-input',
  standalone: true,
  template: `<h1>User {{ id }} ({{ mode }})</h1>`,
})
export class UserDetailInputComponent {
  @Input() id = '';
  @Input() mode = '';
}
```

## Functional Guards

### Auth Guard

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';

export const authGuard: CanActivateFn = (_route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isAuthenticated()) {
    return true;
  }

  return router.createUrlTree(['/login'], {
    queryParams: { returnUrl: state.url },
  });
};

// Usage
{
  path: 'dashboard',
  component: DashboardComponent,
  canActivate: [authGuard],
}
```

### Role Guard

```typescript
import { CanActivateFn, Router } from '@angular/router';
import { inject } from '@angular/core';

export const roleGuard = (allowedRoles: string[]): CanActivateFn => {
  return () => {
    const authService = inject(AuthService);
    const router = inject(Router);

    const userRole = authService.currentUser()?.role;
    if (userRole && allowedRoles.includes(userRole)) {
      return true;
    }

    return router.createUrlTree(['/unauthorized']);
  };
};
```

### CanDeactivate Guard

```typescript
import { CanDeactivateFn } from '@angular/router';

export interface CanLeave {
  canDeactivate: () => boolean | Promise<boolean>;
}

export const unsavedChangesGuard: CanDeactivateFn<CanLeave> = component => {
  if (component.canDeactivate()) {
    return true;
  }

  return confirm('You have unsaved changes. Leave anyway?');
};

// Usage
{
  path: 'edit/:id',
  component: EditComponent,
  canDeactivate: [unsavedChangesGuard],
}
```

## Resolvers

Pre-fetch data before route activation:

```typescript
import { inject } from '@angular/core';
import { ResolveFn } from '@angular/router';

export const userResolver: ResolveFn<User> = route => {
  const userService = inject(UserService);
  const id = route.paramMap.get('id')!;
  return userService.getById(id);
};

// Route config
{
  path: 'users/:id',
  component: UserDetailComponent,
  resolve: { user: userResolver },
}

// Component
import { Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { map } from 'rxjs';

@Component({
  selector: 'app-user-detail',
  standalone: true,
  template: `<pre>{{ (user$ | async) | json }}</pre>`,
})
export class UserDetailComponent {
  private route = inject(ActivatedRoute);
  readonly user$ = this.route.data.pipe(map(data => data['user'] as User));
}
```

## Nested Routes

```typescript
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

export const routes: Routes = [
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

@Component({
  selector: 'app-products-layout',
  standalone: true,
  imports: [RouterOutlet],
  template: `
    <h1>Products</h1>
    <router-outlet></router-outlet>
  `,
})
export class ProductsLayoutComponent {}
```

## Programmatic Navigation

```typescript
import { Component, inject } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';

@Component({
  selector: 'app-product-actions',
  standalone: true,
  template: `...`,
})
export class ProductActionsComponent {
  private router = inject(Router);
  private route = inject(ActivatedRoute);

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

// Access via ActivatedRoute
import { Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { map } from 'rxjs';

@Component({
  selector: 'app-admin',
  standalone: true,
  template: `<h1>{{ (title$ | async) ?? '' }}</h1>`,
})
export class AdminComponent {
  private route = inject(ActivatedRoute);

  readonly title$ = this.route.data.pipe(map(data => data['title'] as string));
}
```

## Router Events

```typescript
import { Component, OnDestroy, inject } from '@angular/core';
import { NavigationEnd, NavigationStart, Router } from '@angular/router';
import { Subscription, filter } from 'rxjs';

@Component({
  selector: 'app-main',
  standalone: true,
  template: `
    <app-loading *ngIf="isNavigating"></app-loading>
    <router-outlet></router-outlet>
  `,
})
export class AppMainComponent implements OnDestroy {
  private router = inject(Router);
  private eventsSub: Subscription;

  isNavigating = false;

  constructor() {
    this.eventsSub = this.router.events
      .pipe(filter(e => e instanceof NavigationStart || e instanceof NavigationEnd))
      .subscribe(event => {
        this.isNavigating = event instanceof NavigationStart;
      });
  }

  ngOnDestroy(): void {
    this.eventsSub.unsubscribe();
  }
}
```

For advanced patterns, see [references/routing-patterns.md](references/routing-patterns.md).
