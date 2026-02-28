---
name: angular-directives
description: Create Angular 14 directives using NgModule-compatible patterns, @Input/@Output, and TemplateRef/ViewContainerRef where needed.
---

# Angular 14 Directives

This skill explicitly targets **Angular 14**.

Use directives when behavior should be reused across multiple components:
- Attribute directives for styling, interaction, and DOM behavior.
- Structural directives for conditional DOM rendering beyond built-in `*ngIf`, `*ngFor`, and `*ngSwitch`.
- Register directives in an `NgModule`.

## Attribute Directive Example: Click Outside

```typescript
import { Directive, ElementRef, EventEmitter, HostListener, Output } from '@angular/core';

@Directive({
  selector: '[appClickOutside]',
})
export class ClickOutsideDirective {
  @Output() appClickOutside = new EventEmitter<void>();

  constructor(private host: ElementRef<HTMLElement>) {}

  @HostListener('document:click', ['$event.target'])
  onDocumentClick(target: EventTarget | null): void {
    if (!target) {
      return;
    }

    const clickedInside = this.host.nativeElement.contains(target as Node);
    if (!clickedInside) {
      this.appClickOutside.emit();
    }
  }
}
```

```html
<div appClickOutside (appClickOutside)="closeMenu()">
  ...
</div>
```

## Attribute Directive Example: Highlight

```typescript
import { Directive, ElementRef, Input, OnChanges, Renderer2, SimpleChanges } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
})
export class HighlightDirective implements OnChanges {
  @Input('appHighlight') color = '#fff59d';

  constructor(
    private host: ElementRef<HTMLElement>,
    private renderer: Renderer2
  ) {}

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['color']) {
      this.renderer.setStyle(this.host.nativeElement, 'backgroundColor', this.color);
    }
  }
}
```

## Structural Directive Example: Unless

```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appUnless]',
})
export class UnlessDirective {
  constructor(
    private templateRef: TemplateRef<unknown>,
    private viewContainer: ViewContainerRef
  ) {}

  @Input()
  set appUnless(condition: boolean) {
    this.viewContainer.clear();

    if (!condition) {
      this.viewContainer.createEmbeddedView(this.templateRef);
    }
  }
}
```

```html
<p *appUnless="isLoading">Data loaded.</p>
```

## NgModule Setup (Angular 14-safe)

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { ClickOutsideDirective } from './click-outside.directive';
import { HighlightDirective } from './highlight.directive';
import { UnlessDirective } from './unless.directive';

@NgModule({
  declarations: [ClickOutsideDirective, HighlightDirective, UnlessDirective],
  imports: [CommonModule],
  exports: [ClickOutsideDirective, HighlightDirective, UnlessDirective],
})
export class SharedDirectivesModule {}
```
