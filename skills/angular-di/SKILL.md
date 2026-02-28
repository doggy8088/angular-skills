---
name: angular-di
description: Implement dependency injection in Angular 14 using constructor injection, InjectionToken, provider configuration, and APP_INITIALIZER for startup tasks.
---

# Angular 14 Dependency Injection

Use Angular 14 DI with constructor injection, tokens, and module-level providers.

## Basic constructor injection

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface User {
  id: number;
  name: string;
}

@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
}
```

```typescript
import { Component, OnInit } from '@angular/core';
import { UserService, User } from './user.service';

@Component({
  selector: 'app-user-list',
  template: `<li *ngFor="let user of users">{{ user.name }}</li>`,
})
export class UserListComponent implements OnInit {
  users: User[] = [];

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.userService.getUsers().subscribe(users => (this.users = users));
  }
}
```

## InjectionToken for typed config

```typescript
import { InjectionToken } from '@angular/core';

export interface AppConfig {
  apiUrl: string;
  featureFlags: { audit: boolean };
}

export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');
```

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { APP_CONFIG } from './app-config.token';

@NgModule({
  imports: [BrowserModule],
  providers: [
    {
      provide: APP_CONFIG,
      useValue: {
        apiUrl: 'https://api.example.com',
        featureFlags: { audit: true },
      },
    },
  ],
})
export class AppModule {}
```

## Using @Inject with tokens

```typescript
import { Inject, Injectable } from '@angular/core';
import { APP_CONFIG, AppConfig } from './app-config.token';

@Injectable({ providedIn: 'root' })
export class ApiBaseUrlService {
  constructor(@Inject(APP_CONFIG) private config: AppConfig) {}

  get url(): string {
    return this.config.apiUrl;
  }
}
```

## APP_INITIALIZER for startup loading

Use `APP_INITIALIZER` in Angular 14 for async bootstrap work (config, auth refresh, etc.).

```typescript
import { APP_INITIALIZER, Injectable, NgModule } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ConfigService {
  load(): Promise<void> {
    return fetch('/assets/app-config.json')
      .then(r => r.json())
      .then(() => undefined);
  }
}

export function initConfig(config: ConfigService): () => Promise<void> {
  return () => config.load();
}

@NgModule({
  providers: [
    {
      provide: APP_INITIALIZER,
      useFactory: initConfig,
      deps: [ConfigService],
      multi: true,
    },
  ],
})
export class AppModule {}
```
