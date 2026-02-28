---
name: angular-directives
description: Create Angular 9 attribute and structural directives using @Input(), HostBinding/HostListener, TemplateRef, and ViewContainerRef.
---

# Angular Directives (Angular 9)

Build reusable behavior in Angular 9 with attribute and structural directives.

## Attribute Directive Example

```typescript
import { Directive, ElementRef, Input, OnChanges, Renderer2, SimpleChanges } from '@angular/core';

@Directive({
  selector: '[appHighlight]'
})
export class HighlightDirective implements OnChanges {
  @Input('appHighlight') color = 'yellow';

  constructor(private readonly el: ElementRef<HTMLElement>, private readonly renderer: Renderer2) {}

  ngOnChanges(changes: SimpleChanges): void {
    if (changes.color) {
      this.renderer.setStyle(this.el.nativeElement, 'backgroundColor', this.color);
    }
  }
}
```

## HostBinding and HostListener

```typescript
import { Directive, HostBinding, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[appButtonState]'
})
export class ButtonStateDirective {
  @Input() appButtonStateDisabled = false;

  @HostBinding('class.is-disabled') get isDisabled(): boolean {
    return this.appButtonStateDisabled;
  }

  @HostListener('click', ['$event'])
  onClick(event: Event): void {
    if (this.appButtonStateDisabled) {
      event.preventDefault();
      event.stopImmediatePropagation();
    }
  }
}
```

## Structural Directive Example

```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appIfRole]'
})
export class IfRoleDirective {
  private hasView = false;

  constructor(
    private readonly templateRef: TemplateRef<unknown>,
    private readonly viewContainer: ViewContainerRef,
    private readonly authService: AuthService
  ) {}

  @Input()
  set appIfRole(role: string) {
    const allowed = this.authService.hasRole(role);
    if (allowed && !this.hasView) {
      this.viewContainer.createEmbeddedView(this.templateRef);
      this.hasView = true;
    } else if (!allowed && this.hasView) {
      this.viewContainer.clear();
      this.hasView = false;
    }
  }
}
```

Usage:

```html
<button [appHighlight]="'lightblue'">Save</button>
<button [appButtonStateDisabled]="isSaving">Submit</button>
<div *appIfRole="'admin'">Admin-only content</div>
```

For advanced directive patterns, see [references/directive-patterns.md](references/directive-patterns.md).

