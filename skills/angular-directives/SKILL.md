---
name: angular-directives
description: Create Angular 8 custom directives with @Directive, @Input/@Output, host bindings/listeners, Renderer2, and structural patterns built with TemplateRef/ViewContainerRef.
---

# Angular 8 Directives

Use this skill to build reusable DOM behavior in Angular 8 applications.

## Angular 8 Compatibility Checklist

- Declare directives in an `NgModule`.
- Use `@Input()` and `@Output()` for directive APIs.
- Use `@HostBinding()` and `@HostListener()` (or `host` metadata) for host interaction.
- Use `Renderer2` and `ElementRef` for safe DOM updates.
- Build structural directives with `TemplateRef` and `ViewContainerRef`.

## 1) Attribute Directive with `@Input()` + `Renderer2`

```typescript
import { Directive, ElementRef, Input, OnChanges, Renderer2, SimpleChanges } from '@angular/core';

@Directive({
  selector: '[appHighlight]'
})
export class HighlightDirective implements OnChanges {
  @Input('appHighlight') highlightColor = '#fff59d';

  constructor(private el: ElementRef, private renderer: Renderer2) {}

  ngOnChanges(changes: SimpleChanges): void {
    if (changes.highlightColor) {
      this.renderer.setStyle(
        this.el.nativeElement,
        'backgroundColor',
        this.highlightColor || '#fff59d'
      );
    }
  }
}
```

```html
<p appHighlight="lightblue">Important notice</p>
<p appHighlight>Default color</p>
```

## 2) Host State and Events with `@HostBinding()` + `@HostListener()`

```typescript
import { Directive, EventEmitter, HostBinding, HostListener, Output } from '@angular/core';

@Directive({
  selector: '[appHoverState]'
})
export class HoverStateDirective {
  @HostBinding('class.is-hovered') isHovered = false;
  @Output() hoverChange = new EventEmitter<boolean>();

  @HostListener('mouseenter')
  onMouseEnter(): void {
    this.isHovered = true;
    this.hoverChange.emit(true);
  }

  @HostListener('mouseleave')
  onMouseLeave(): void {
    this.isHovered = false;
    this.hoverChange.emit(false);
  }
}
```

```html
<button appHoverState (hoverChange)="logHover($event)">Save</button>
```

## 3) Host Metadata Style (Angular 8 Compatible)

```typescript
import { Directive } from '@angular/core';

@Directive({
  selector: '[appFocusRing]',
  host: {
    '(focus)': 'onFocus()',
    '(blur)': 'onBlur()',
    '[class.focus-ring]': 'focused'
  }
})
export class FocusRingDirective {
  focused = false;

  onFocus(): void {
    this.focused = true;
  }

  onBlur(): void {
    this.focused = false;
  }
}
```

## 4) Click-Outside Pattern with `Renderer2.listen`

```typescript
import { DOCUMENT } from '@angular/common';
import {
  Directive,
  ElementRef,
  EventEmitter,
  Inject,
  OnDestroy,
  OnInit,
  Output,
  Renderer2
} from '@angular/core';

@Directive({
  selector: '[appClickOutside]'
})
export class ClickOutsideDirective implements OnInit, OnDestroy {
  @Output() clickOutside = new EventEmitter<void>();
  private stopListening: (() => void) | null = null;

  constructor(
    private el: ElementRef,
    private renderer: Renderer2,
    @Inject(DOCUMENT) private document: Document
  ) {}

  ngOnInit(): void {
    this.stopListening = this.renderer.listen(this.document, 'click', (event: MouseEvent) => {
      const target = event.target as Node;
      if (target && !this.el.nativeElement.contains(target)) {
        this.clickOutside.emit();
      }
    });
  }

  ngOnDestroy(): void {
    if (this.stopListening) {
      this.stopListening();
      this.stopListening = null;
    }
  }
}
```

```html
<div appClickOutside (clickOutside)="closePanel()"></div>
```

## 5) Structural Directive with `TemplateRef` + `ViewContainerRef`

```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appUnless]'
})
export class UnlessDirective {
  private hasView = false;

  constructor(
    private templateRef: TemplateRef<any>,
    private viewContainer: ViewContainerRef
  ) {}

  @Input()
  set appUnless(condition: boolean) {
    if (!condition && !this.hasView) {
      this.viewContainer.createEmbeddedView(this.templateRef);
      this.hasView = true;
    } else if (condition && this.hasView) {
      this.viewContainer.clear();
      this.hasView = false;
    }
  }
}
```

```html
<div *appUnless="isLoading">Data is ready.</div>
```

## 6) Structural Directive with Context

```typescript
import { Directive, Input, OnChanges, SimpleChanges, TemplateRef, ViewContainerRef } from '@angular/core';

interface LetContext<T> {
  $implicit: T;
  appLet: T;
}

@Directive({
  selector: '[appLet]'
})
export class LetDirective<T> implements OnChanges {
  @Input() appLet: T;
  private context: LetContext<T> = { $implicit: null as any, appLet: null as any };

  constructor(
    private templateRef: TemplateRef<LetContext<T>>,
    private viewContainer: ViewContainerRef
  ) {
    this.viewContainer.createEmbeddedView(this.templateRef, this.context);
  }

  ngOnChanges(changes: SimpleChanges): void {
    if (changes.appLet) {
      this.context.$implicit = this.appLet;
      this.context.appLet = this.appLet;
    }
  }
}
```

```html
<ng-container *appLet="user as currentUser">
  <h3>{{ currentUser.name }}</h3>
</ng-container>
```

## 7) Register Directives in an NgModule

```typescript
import { NgModule } from '@angular/core';

@NgModule({
  declarations: [
    HighlightDirective,
    HoverStateDirective,
    FocusRingDirective,
    ClickOutsideDirective,
    UnlessDirective,
    LetDirective
  ],
  exports: [
    HighlightDirective,
    HoverStateDirective,
    FocusRingDirective,
    ClickOutsideDirective,
    UnlessDirective,
    LetDirective
  ]
})
export class SharedDirectivesModule {}
```

Use this module from feature modules that need these directives.
