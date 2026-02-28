---
name: angular-directives
description: Create custom directives in Angular 16+ for DOM manipulation and behavior extension. Use for attribute directives, structural directives for dynamic rendering, and host directive composition. Triggers on reusable DOM behavior and directive-based component composition.
---

# Angular Directives

Create custom directives for reusable DOM behavior in Angular 16+.

## Attribute Directives

Modify an element's appearance or behavior:

```typescript
import { Directive, ElementRef, Input, OnChanges, inject } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  standalone: true,
})
export class HighlightDirective implements OnChanges {
  private el = inject(ElementRef<HTMLElement>);

  @Input('appHighlight') color = 'yellow';

  ngOnChanges(): void {
    this.el.nativeElement.style.backgroundColor = this.color;
  }
}

// Usage: <p appHighlight="lightblue">Highlighted text</p>
// Usage: <p appHighlight>Default yellow highlight</p>
```

### Using host Property

Use `host` metadata for host listeners and host bindings:

```typescript
import { Directive, ElementRef, Input, OnDestroy, inject } from '@angular/core';

@Directive({
  selector: '[appTooltip]',
  standalone: true,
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
  private tooltipEl: HTMLElement | null = null;
  private el = inject(ElementRef<HTMLElement>);

  show(): void {
    if (!this.text || this.tooltipEl) {
      return;
    }

    this.tooltipEl = document.createElement('div');
    this.tooltipEl.id = this.tooltipId;
    this.tooltipEl.className = `tooltip tooltip-${this.position}`;
    this.tooltipEl.textContent = this.text;
    this.tooltipEl.setAttribute('role', 'tooltip');
    document.body.appendChild(this.tooltipEl);
    this.positionTooltip();
  }

  hide(): void {
    this.tooltipEl?.remove();
    this.tooltipEl = null;
  }

  ngOnDestroy(): void {
    this.hide();
  }

  private positionTooltip(): void {
    const hostRect = this.el.nativeElement.getBoundingClientRect();
    if (!this.tooltipEl) {
      return;
    }

    this.tooltipEl.style.top = `${hostRect.bottom + window.scrollY + 8}px`;
    this.tooltipEl.style.left = `${hostRect.left + window.scrollX}px`;
  }
}

// Usage: <button appTooltip="Click to save" position="bottom">Save</button>
```

### Class and Style Manipulation

```typescript
import { Directive, Input, booleanAttribute } from '@angular/core';

@Directive({
  selector: '[appButton]',
  standalone: true,
  host: {
    'class': 'btn',
    '[class.btn-primary]': 'variant === "primary"',
    '[class.btn-secondary]': 'variant === "secondary"',
    '[class.btn-sm]': 'size === "small"',
    '[class.btn-lg]': 'size === "large"',
    '[class.disabled]': 'disabled',
    '[attr.disabled]': 'disabled ? "" : null',
  },
})
export class ButtonDirective {
  @Input() variant: 'primary' | 'secondary' = 'primary';
  @Input() size: 'small' | 'medium' | 'large' = 'medium';
  @Input({ transform: booleanAttribute }) disabled = false;
}

// Usage: <button appButton variant="primary" size="large">Click</button>
```

### Event Handling

```typescript
import { Directive, ElementRef, EventEmitter, Output, inject } from '@angular/core';

@Directive({
  selector: '[appClickOutside]',
  standalone: true,
  host: {
    '(document:click)': 'onDocumentClick($event)',
  },
})
export class ClickOutsideDirective {
  private el = inject(ElementRef<HTMLElement>);

  @Output() clickOutside = new EventEmitter<void>();

  onDocumentClick(event: MouseEvent): void {
    if (!this.el.nativeElement.contains(event.target as Node)) {
      this.clickOutside.emit();
    }
  }
}

// Usage: <div appClickOutside (clickOutside)="closeMenu()">...</div>
```

### Keyboard Shortcuts

```typescript
import { Directive, EventEmitter, Input, Output, booleanAttribute } from '@angular/core';

@Directive({
  selector: '[appShortcut]',
  standalone: true,
  host: {
    '(document:keydown)': 'onKeydown($event)',
  },
})
export class ShortcutDirective {
  @Input('appShortcut') key = '';
  @Input({ transform: booleanAttribute }) ctrl = false;
  @Input({ transform: booleanAttribute }) shift = false;
  @Input({ transform: booleanAttribute }) alt = false;

  @Output() triggered = new EventEmitter<KeyboardEvent>();

  onKeydown(event: KeyboardEvent): void {
    const keyMatch = event.key.toLowerCase() === this.key.toLowerCase();
    const ctrlMatch = this.ctrl ? event.ctrlKey || event.metaKey : !event.ctrlKey && !event.metaKey;
    const shiftMatch = this.shift ? event.shiftKey : !event.shiftKey;
    const altMatch = this.alt ? event.altKey : !event.altKey;

    if (keyMatch && ctrlMatch && shiftMatch && altMatch) {
      event.preventDefault();
      this.triggered.emit(event);
    }
  }
}

// Usage: <button appShortcut="s" ctrl (triggered)="save()">Save (Ctrl+S)</button>
```

## Structural Directives

Use structural directives for dynamic insertion patterns (portals, lazy render, template composition). For standard control flow, use `*ngIf`, `*ngFor`, and `[ngSwitch]`.

### Portal Directive

```typescript
import {
  Directive,
  EmbeddedViewRef,
  Input,
  OnDestroy,
  OnInit,
  TemplateRef,
  ViewContainerRef,
  inject,
} from '@angular/core';

@Directive({
  selector: '[appPortal]',
  standalone: true,
})
export class PortalDirective implements OnInit, OnDestroy {
  private templateRef = inject(TemplateRef<unknown>);
  private viewContainerRef = inject(ViewContainerRef);
  private viewRef: EmbeddedViewRef<unknown> | null = null;

  @Input('appPortal') target: string | HTMLElement = 'body';

  ngOnInit(): void {
    const container = this.getContainer();
    if (!container) {
      return;
    }

    this.viewRef = this.viewContainerRef.createEmbeddedView(this.templateRef);
    this.viewRef.rootNodes.forEach(node => container.appendChild(node));
  }

  ngOnDestroy(): void {
    this.viewRef?.destroy();
  }

  private getContainer(): HTMLElement | null {
    if (typeof this.target === 'string') {
      return document.querySelector(this.target);
    }

    return this.target;
  }
}

// Usage:
// <div *appPortal="'body'">
//   <div class="modal">Modal content</div>
// </div>
```

### Lazy Render Directive

```typescript
import { Directive, Input, TemplateRef, ViewContainerRef, inject } from '@angular/core';

@Directive({
  selector: '[appLazyRender]',
  standalone: true,
})
export class LazyRenderDirective {
  private templateRef = inject(TemplateRef<unknown>);
  private viewContainer = inject(ViewContainerRef);
  private rendered = false;

  @Input('appLazyRender')
  set condition(value: boolean) {
    if (value && !this.rendered) {
      this.viewContainer.createEmbeddedView(this.templateRef);
      this.rendered = true;
    }
  }
}

// Usage:
// <div *appLazyRender="activeTab === 'reports'">
//   <app-heavy-reports></app-heavy-reports>
// </div>
```

### Template Outlet with Context

```typescript
import {
  Directive,
  EmbeddedViewRef,
  Input,
  OnChanges,
  SimpleChanges,
  TemplateRef,
  ViewContainerRef,
  inject,
} from '@angular/core';

interface TemplateContext<T> {
  $implicit: T;
  item: T;
  index: number;
}

@Directive({
  selector: '[appTemplateOutlet]',
  standalone: true,
})
export class TemplateOutletDirective<T> implements OnChanges {
  private viewContainer = inject(ViewContainerRef);
  private currentView: EmbeddedViewRef<TemplateContext<T>> | null = null;

  @Input('appTemplateOutlet') template!: TemplateRef<TemplateContext<T>>;
  @Input('appTemplateOutletContext') context!: T;
  @Input('appTemplateOutletIndex') index = 0;

  ngOnChanges(changes: SimpleChanges): void {
    if (!this.template || (!changes['template'] && !changes['context'] && !changes['index'])) {
      return;
    }

    this.viewContainer.clear();
    this.currentView = this.viewContainer.createEmbeddedView(this.template, {
      $implicit: this.context,
      item: this.context,
      index: this.index,
    });
  }
}

// Usage:
// <ng-template #itemTemplate let-item let-i="index">
//   <div>{{ i }}: {{ item.name }}</div>
// </ng-template>
// <ng-container *appTemplateOutlet="itemTemplate; context: item; index: i"></ng-container>
```

## Host Directives

Compose reusable directives on components or other directives (supported in Angular 16).

```typescript
import { Component, Directive, EventEmitter, Output, Input, booleanAttribute, inject } from '@angular/core';

@Directive({
  selector: '[focusable]',
  standalone: true,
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
  standalone: true,
  host: {
    '[class.disabled]': 'disabled',
    '[attr.aria-disabled]': 'disabled',
  },
})
export class DisableableDirective {
  @Input({ transform: booleanAttribute }) disabled = false;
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
    '(click)': 'onClick($event)',
    '(keydown.enter)': 'onClick($event)',
    '(keydown.space)': 'onSpace($event)',
  },
  template: `<ng-content></ng-content>`,
})
export class CustomButtonComponent {
  private disableable = inject(DisableableDirective);

  @Output() clicked = new EventEmitter<void>();

  onClick(event: Event): void {
    if (this.disableable.disabled) {
      event.preventDefault();
      event.stopPropagation();
      return;
    }

    this.clicked.emit();
  }

  onSpace(event: KeyboardEvent): void {
    event.preventDefault();
    this.onClick(event);
  }
}

// Usage: <app-custom-button disabled>Click me</app-custom-button>
```

### Exposing Host Directive Outputs

```typescript
@Directive({
  selector: '[hoverable]',
  standalone: true,
  host: {
    '(mouseenter)': 'onEnter()',
    '(mouseleave)': 'onLeave()',
    '[class.hovered]': 'isHovered',
  },
})
export class HoverableDirective {
  isHovered = false;

  @Output() hoverChange = new EventEmitter<boolean>();

  onEnter(): void {
    this.isHovered = true;
    this.hoverChange.emit(true);
  }

  onLeave(): void {
    this.isHovered = false;
    this.hoverChange.emit(false);
  }
}

@Component({
  selector: 'app-card',
  standalone: true,
  hostDirectives: [
    {
      directive: HoverableDirective,
      outputs: ['hoverChange'],
    },
  ],
  template: `<ng-content></ng-content>`,
})
export class CardComponent {}

// Usage: <app-card (hoverChange)="onHover($event)">...</app-card>
```

## Directive Composition API

```typescript
@Directive({
  selector: '[withRipple]',
  standalone: true,
})
export class RippleDirective {
  // Ripple effect implementation
}

@Directive({
  selector: '[withElevation]',
  standalone: true,
})
export class ElevationDirective {
  @Input() elevation = 2;
}

@Component({
  selector: 'app-material-button',
  standalone: true,
  hostDirectives: [
    RippleDirective,
    {
      directive: ElevationDirective,
      inputs: ['elevation'],
    },
    {
      directive: DisableableDirective,
      inputs: ['disabled'],
    },
  ],
  template: `<ng-content></ng-content>`,
})
export class MaterialButtonComponent {}
```

For advanced patterns, see [references/directive-patterns.md](references/directive-patterns.md).
