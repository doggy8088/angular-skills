---
name: angular-directives
description: Create Angular 15 directives using @Input/@Output (EventEmitter), Renderer2, and ViewContainerRef. Use for attribute directives, custom structural directives, and directive composition with hostDirectives.
---

# Angular Directives

Create reusable Angular 15 directives for behavior and DOM updates.

## Attribute Directives

Modify appearance or behavior of host elements:

```typescript
import { Directive, ElementRef, Input, OnChanges, Renderer2, SimpleChanges } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
})
export class HighlightDirective implements OnChanges {
  @Input('appHighlight') color = 'yellow';

  constructor(
    private elementRef: ElementRef<HTMLElement>,
    private renderer: Renderer2,
  ) {}

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['color']) {
      const value = this.color || 'yellow';
      this.renderer.setStyle(this.elementRef.nativeElement, 'backgroundColor', value);
    }
  }
}
```

## Using the `host` Property

Use `host` to connect host attributes and events.

```typescript
import { Directive, ElementRef, Input, OnDestroy, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appTooltip]',
  host: {
    '(mouseenter)': 'show()',
    '(mouseleave)': 'hide()',
    '[attr.aria-describedby]': 'tooltipId',
  },
})
export class TooltipDirective implements OnDestroy {
  @Input('appTooltip') text = '';
  @Input() position: 'top' | 'bottom' | 'left' | 'right' = 'top';

  tooltipId = `tooltip-${Math.random().toString(36).slice(2)}`;
  private tooltipElement: HTMLElement | null = null;

  constructor(
    private elementRef: ElementRef<HTMLElement>,
    private renderer: Renderer2,
  ) {}

  show(): void {
    if (!this.text || this.tooltipElement) {
      return;
    }

    const tooltip = this.renderer.createElement('div');
    this.renderer.setProperty(tooltip, 'id', this.tooltipId);
    this.renderer.addClass(tooltip, 'tooltip');
    this.renderer.addClass(tooltip, `tooltip-${this.position}`);
    this.renderer.setAttribute(tooltip, 'role', 'tooltip');
    this.renderer.setProperty(tooltip, 'textContent', this.text);

    this.renderer.appendChild(document.body, tooltip);
    this.tooltipElement = tooltip;
    this.positionTooltip();
  }

  hide(): void {
    if (this.tooltipElement) {
      this.renderer.removeChild(document.body, this.tooltipElement);
      this.tooltipElement = null;
    }
  }

  ngOnDestroy(): void {
    this.hide();
  }

  private positionTooltip(): void {
    const hostRect = this.elementRef.nativeElement.getBoundingClientRect();
    if (!this.tooltipElement) {
      return;
    }

    this.renderer.setStyle(this.tooltipElement, 'position', 'fixed');
    this.renderer.setStyle(this.tooltipElement, 'top', `${hostRect.bottom + 8}px`);
    this.renderer.setStyle(this.tooltipElement, 'left', `${hostRect.left}px`);
  }
}
```

## Event Handling

Use `@Output()` to emit directive events.

```typescript
import { Directive, ElementRef, EventEmitter, Output } from '@angular/core';

@Directive({
  selector: '[appClickOutside]',
  host: {
    '(document:click)': 'onDocumentClick($event)',
  },
})
export class ClickOutsideDirective {
  @Output() clickOutside = new EventEmitter<void>();

  constructor(private elementRef: ElementRef<HTMLElement>) {}

  onDocumentClick(event: MouseEvent): void {
    const target = event.target as Node | null;
    if (target && !this.elementRef.nativeElement.contains(target)) {
      this.clickOutside.emit();
    }
  }
}
```

## Keyboard Shortcuts

```typescript
import { Directive, EventEmitter, Input, Output } from '@angular/core';

@Directive({
  selector: '[appShortcut]',
  host: {
    '(document:keydown)': 'onKeydown($event)',
  },
})
export class ShortcutDirective {
  @Input('appShortcut') key = '';
  @Input() ctrl = false;
  @Input() shift = false;
  @Input() alt = false;

  @Output() triggered = new EventEmitter<KeyboardEvent>();

  onKeydown(event: KeyboardEvent): void {
    const keyMatch = event.key.toLowerCase() === this.key.toLowerCase();
    const ctrlMatch = this.ctrl ? (event.ctrlKey || event.metaKey) : (!event.ctrlKey && !event.metaKey);
    const shiftMatch = this.shift ? event.shiftKey : !event.shiftKey;
    const altMatch = this.alt ? event.altKey : !event.altKey;

    if (keyMatch && ctrlMatch && shiftMatch && altMatch) {
      event.preventDefault();
      this.triggered.emit(event);
    }
  }
}
```

## Structural Directives

Use custom structural directives for advanced DOM scenarios.  
For normal conditional/loop/switch rendering in templates, use `*ngIf`, `*ngFor`, and `[ngSwitch]`.

```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appIfRole]',
})
export class IfRoleDirective {
  private userRoles: string[] = [];
  private requiredRole = '';
  private hasView = false;

  constructor(
    private templateRef: TemplateRef<unknown>,
    private viewContainerRef: ViewContainerRef,
  ) {}

  @Input()
  set appIfRole(role: string) {
    this.requiredRole = role;
    this.updateView();
  }

  @Input()
  set appIfRoleUserRoles(roles: string[]) {
    this.userRoles = roles ?? [];
    this.updateView();
  }

  private updateView(): void {
    const canShow = this.requiredRole !== '' && this.userRoles.includes(this.requiredRole);

    if (canShow && !this.hasView) {
      this.viewContainerRef.createEmbeddedView(this.templateRef);
      this.hasView = true;
    } else if (!canShow && this.hasView) {
      this.viewContainerRef.clear();
      this.hasView = false;
    }
  }
}
```

Usage:

```html
<div *appIfRole="'admin'; appIfRoleUserRoles: currentUser.roles">
  Admin-only actions
</div>
```

## Directive Composition (Angular 15)

Compose reusable behaviors with `hostDirectives`.

```typescript
import { Component, Directive, EventEmitter, Input, Output } from '@angular/core';

@Directive({
  selector: '[focusable]',
  host: {
    'tabindex': '0',
    '(focus)': 'onFocus()',
    '(blur)': 'onBlur()',
    '[class.focused]': 'isFocused',
  },
})
export class FocusableDirective {
  isFocused = false;

  onFocus(): void {
    this.isFocused = true;
  }

  onBlur(): void {
    this.isFocused = false;
  }
}

@Directive({
  selector: '[disableable]',
  host: {
    '[class.disabled]': 'disabled',
    '[attr.aria-disabled]': 'disabled',
  },
})
export class DisableableDirective {
  @Input() disabled = false;
}

@Component({
  selector: 'app-custom-button',
  standalone: true,
  hostDirectives: [
    FocusableDirective,
    {
      directive: DisableableDirective,
      inputs: ['disabled'],
    },
  ],
  host: {
    'role': 'button',
    '(click)': 'onClick()',
    '(keydown.enter)': 'onClick()',
    '(keydown.space)': 'onSpace($event)',
  },
  template: `<ng-content></ng-content>`,
})
export class CustomButtonComponent {
  @Output() clicked = new EventEmitter<void>();

  constructor(private disableable: DisableableDirective) {}

  onClick(): void {
    if (!this.disableable.disabled) {
      this.clicked.emit();
    }
  }

  onSpace(event: KeyboardEvent): void {
    event.preventDefault();
    this.onClick();
  }
}
```

For advanced patterns, see [references/directive-patterns.md](references/directive-patterns.md).
