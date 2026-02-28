---
name: angular-routing
description: Implement routing in Angular 10 using RouterModule.forRoot/forChild, lazy-loaded modules, ActivatedRoute, and class-based guards/resolvers.
---

# Angular Routing (Angular 10)

Configure routing in Angular 10 with `RouterModule.forRoot`, feature modules, and class-based guards/resolvers.

## App Routing Module

```typescript
const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule)
  },
  { path: '**', component: NotFoundComponent }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```

## Feature Routing with forChild

```typescript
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

## Route Params and Query Params

```typescript
export class UserDetailComponent implements OnInit {
  userId = '';
  tab = 'profile';

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.route.paramMap.subscribe(params => {
      this.userId = params.get('id') || '';
    });

    this.route.queryParamMap.subscribe(params => {
      this.tab = params.get('tab') || 'profile';
    });
  }
}
```

## Class-based Guard

```typescript
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot): boolean | UrlTree {
    if (this.authService.isAuthenticated()) {
      return true;
    }

    return this.router.createUrlTree(['/login'], {
      queryParams: { returnUrl: state.url }
    });
  }
}
```

## Class-based Resolver

```typescript
@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(private users: UserService) {}

  resolve(route: ActivatedRouteSnapshot): Observable<User> {
    const id = route.paramMap.get('id') || '';
    return this.users.getUser(id);
  }
}
```

## Navigation

```typescript
this.router.navigate(['/users', id]);
this.router.navigate(['/search'], { queryParams: { q: term, page: 1 } });
```
