---
name: angular-directives
description: Create Angular 13 directives with NgModule architecture and stable APIs. Use @Input for directive configuration, @HostBinding/@HostListener for host interaction, and module declarations/exports.
---

# Angular Directives

**Angular 13 scope:** Use NgModule-based architecture and stable Angular 13 APIs only. Declare directives in `NgModule` and export them for reuse.

## Canonical Attribute Directive (@Input + @HostBinding + @HostListener)

```typescript
import { Directive, HostBinding, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
})
export class HighlightDirective {
  @Input('appHighlight') highlightColor = 'yellow';

  @HostBinding('style.transition') transition = 'background-color 150ms ease';
  @HostBinding('style.backgroundColor') backgroundColor: string | null = null;

  @HostListener('mouseenter')
  onMouseEnter(): void {
    this.backgroundColor = this.highlightColor || 'yellow';
  }

  @HostListener('mouseleave')
  onMouseLeave(): void {
    this.backgroundColor = null;
  }
}
```

## Directive Output Pattern

```typescript
import { Directive, ElementRef, EventEmitter, HostListener, Output } from '@angular/core';

@Directive({
  selector: '[appClickOutside]',
})
export class ClickOutsideDirective {
  @Output() appClickOutside = new EventEmitter<void>();

  constructor(private readonly elementRef: ElementRef<HTMLElement>) {}

  @HostListener('document:click', ['$event'])
  onDocumentClick(event: MouseEvent): void {
    const clickedInside = this.elementRef.nativeElement.contains(event.target as Node);
    if (!clickedInside) {
      this.appClickOutside.emit();
    }
  }
}
```

## Template Control Flow (Angular 13)

For conditionals, loops, and switch templates, use built-in directives.

```html
<div *ngIf="isOpen">
  <p *ngFor="let item of items">{{ item.name }}</p>
</div>

<div [ngSwitch]="mode">
  <span *ngSwitchCase="'view'">View mode</span>
  <span *ngSwitchCase="'edit'">Edit mode</span>
  <span *ngSwitchDefault>Unknown mode</span>
</div>
```

## NgModule Declarations and Exports

```typescript
import { CommonModule } from '@angular/common';
import { NgModule } from '@angular/core';
import { ClickOutsideDirective } from './click-outside.directive';
import { HighlightDirective } from './highlight.directive';

@NgModule({
  declarations: [HighlightDirective, ClickOutsideDirective],
  imports: [CommonModule],
  exports: [HighlightDirective, ClickOutsideDirective],
})
export class SharedDirectivesModule {}
```

## Do not use in Angular 13

- Standalone directive/component defaults
- Native control flow blocks (`@if`, `@for`, `@switch`)
- Signal APIs (`input()`, `output()`, `computed()`, `effect()`, `signal()`)
- `hostDirectives` / Directive Composition API
- `afterNextRender` / `afterRender`

For advanced patterns, see [references/directive-patterns.md](references/directive-patterns.md).
