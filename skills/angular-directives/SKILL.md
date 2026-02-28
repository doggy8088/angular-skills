---
name: angular-directives
description: Create custom directives in Angular 11 for reusable DOM behavior and structural rendering. Use for attribute directives, event handling, and TemplateRef/ViewContainerRef structural directives. Use *ngIf/*ngFor/*ngSwitch for standard control flow.
---

# Angular Directives

Create custom directives for reusable DOM behavior in Angular 11 applications.

## Attribute Directives

Modify the appearance or behavior of an element:

```typescript
import { Directive, ElementRef, Input, OnChanges, Renderer2, SimpleChanges } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
})
export class HighlightDirective implements OnChanges {
  @Input('appHighlight') color = 'yellow';

  constructor(
    private el: ElementRef<HTMLElement>,
    private renderer: Renderer2,
  ) {}

  ngOnChanges(changes: SimpleChanges): void {
    if (changes.color) {
      this.renderer.setStyle(this.el.nativeElement, 'backgroundColor', this.color || 'yellow');
    }
  }
}

// Usage: <p appHighlight="lightblue">Highlighted text</p>
// Usage: <p appHighlight>Default yellow highlight</p>
```

### Host Bindings and Listeners

Use `@HostBinding`/`@HostListener` to manage host attributes and events:

```typescript
import { Directive, ElementRef, HostBinding, HostListener, Input, OnDestroy, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appTooltip]',
})
export class TooltipDirective implements OnDestroy {
  @Input('appTooltip') text = '';
  @Input() position: 'top' | 'bottom' | 'left' | 'right' = 'top';

  @HostBinding('attr.aria-describedby') tooltipId: string | null = null;

  private tooltipEl: HTMLElement | null = null;

  constructor(
    private el: ElementRef<HTMLElement>,
    private renderer: Renderer2,
  ) {}

  @HostListener('mouseenter')
  show(): void {
    if (!this.text || this.tooltipEl) {
      return;
    }

    const tooltip = this.renderer.createElement('div');
    const id = 'tooltip-' + Date.now();

    this.renderer.setAttribute(tooltip, 'id', id);
    this.renderer.setAttribute(tooltip, 'role', 'tooltip');
    this.renderer.addClass(tooltip, 'tooltip');
    this.renderer.addClass(tooltip, 'tooltip-' + this.position);
    this.renderer.setProperty(tooltip, 'textContent', this.text);
    this.renderer.appendChild(document.body, tooltip);

    this.tooltipId = id;
    this.tooltipEl = tooltip;
  }

  @HostListener('mouseleave')
  hide(): void {
    if (!this.tooltipEl) {
      return;
    }

    this.renderer.removeChild(document.body, this.tooltipEl);
    this.tooltipEl = null;
    this.tooltipId = null;
  }

  ngOnDestroy(): void {
    this.hide();
  }
}

// Usage: <button appTooltip="Click to save" position="bottom">Save</button>
```

### Class and Style Manipulation

```typescript
import { Directive, HostBinding, Input } from '@angular/core';

@Directive({
  selector: '[appButton]',
})
export class ButtonDirective {
  @Input() variant: 'primary' | 'secondary' = 'primary';
  @Input() size: 'small' | 'medium' | 'large' = 'medium';
  @Input() disabled = false;

  @HostBinding('class.btn') readonly baseClass = true;

  @HostBinding('class.btn-primary')
  get isPrimary(): boolean {
    return this.variant === 'primary';
  }

  @HostBinding('class.btn-secondary')
  get isSecondary(): boolean {
    return this.variant === 'secondary';
  }

  @HostBinding('class.btn-sm')
  get isSmall(): boolean {
    return this.size === 'small';
  }

  @HostBinding('class.btn-lg')
  get isLarge(): boolean {
    return this.size === 'large';
  }

  @HostBinding('class.disabled')
  get isDisabled(): boolean {
    return this.disabled;
  }

  @HostBinding('attr.disabled')
  get disabledAttr(): '' | null {
    return this.disabled ? '' : null;
  }
}

// Usage: <button appButton variant="primary" size="large">Click</button>
```

### Event Handling

```typescript
import { Directive, ElementRef, EventEmitter, HostListener, Output } from '@angular/core';

@Directive({
  selector: '[appClickOutside]',
})
export class ClickOutsideDirective {
  @Output() clickOutside = new EventEmitter<void>();

  constructor(private el: ElementRef<HTMLElement>) {}

  @HostListener('document:click', ['$event'])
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
import { Directive, EventEmitter, HostListener, Input, Output } from '@angular/core';

@Directive({
  selector: '[appShortcut]',
})
export class ShortcutDirective {
  @Input('appShortcut') key = '';
  @Input() ctrl = false;
  @Input() shift = false;
  @Input() alt = false;

  @Output() triggered = new EventEmitter<KeyboardEvent>();

  @HostListener('document:keydown', ['$event'])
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

// Usage: <button appShortcut="s" [ctrl]="true" (triggered)="save()">Save (Ctrl+S)</button>
```

## Structural Directives

Use custom structural directives for DOM manipulation beyond standard control flow. Use `*ngIf`, `*ngFor`, and `[ngSwitch]` for normal conditionals and loops.

### Portal Directive

Render content in a different DOM location:

```typescript
import { Directive, EmbeddedViewRef, Input, OnDestroy, OnInit, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appPortal]',
})
export class PortalDirective implements OnInit, OnDestroy {
  @Input('appPortal') target: string | HTMLElement = 'body';

  private viewRef: EmbeddedViewRef<any> | null = null;

  constructor(
    private templateRef: TemplateRef<any>,
    private viewContainerRef: ViewContainerRef,
  ) {}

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

// Usage: Render modal at body level
// <div *appPortal="'body'">
//   <div class="modal">Modal content</div>
// </div>
```

### Lazy Render Directive

Defer rendering until a condition is first met:

```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appLazyRender]',
})
export class LazyRenderDirective {
  private rendered = false;

  constructor(
    private templateRef: TemplateRef<any>,
    private viewContainer: ViewContainerRef,
  ) {}

  @Input()
  set appLazyRender(condition: boolean) {
    if (condition && !this.rendered) {
      this.viewContainer.createEmbeddedView(this.templateRef);
      this.rendered = true;
    }
  }
}

// Usage: Render heavy component only when tab is first activated
// <div *appLazyRender="activeTab === 'reports'">
//   <app-heavy-reports></app-heavy-reports>
// </div>
```

### Template Outlet with Context

```typescript
import { Directive, Input, OnChanges, TemplateRef, ViewContainerRef } from '@angular/core';

interface TemplateContext<T> {
  $implicit: T;
  item: T;
  index: number;
}

@Directive({
  selector: '[appTemplateOutlet]',
})
export class TemplateOutletDirective<T> implements OnChanges {
  @Input('appTemplateOutlet') template: TemplateRef<TemplateContext<T>> | null = null;
  @Input('appTemplateOutletContext') context!: T;
  @Input('appTemplateOutletIndex') index = 0;

  constructor(private viewContainer: ViewContainerRef) {}

  ngOnChanges(): void {
    this.viewContainer.clear();

    if (!this.template) {
      return;
    }

    this.viewContainer.createEmbeddedView(this.template, {
      $implicit: this.context,
      item: this.context,
      index: this.index,
    });
  }
}

// Usage: Custom list with template
// <ng-template #itemTemplate let-item let-i="index">
//   <div>{{ i }}: {{ item.name }}</div>
// </ng-template>
// <ng-container *appTemplateOutlet="itemTemplate; context: item; index: i"></ng-container>
```

## Composing Behaviors in Angular 11

Angular 11 does not support `hostDirectives` or the Directive Composition API. Compose behavior by applying multiple directives to the same host element.

```typescript
import { Directive, EventEmitter, HostBinding, HostListener, Input, Output } from '@angular/core';

@Directive({ selector: '[appFocusable]' })
export class FocusableDirective {
  @HostBinding('attr.tabindex') tabIndex = 0;
  @HostBinding('class.focused') isFocused = false;

  @HostListener('focus')
  onFocus(): void {
    this.isFocused = true;
  }

  @HostListener('blur')
  onBlur(): void {
    this.isFocused = false;
  }
}

@Directive({ selector: '[appDisableable]' })
export class DisableableDirective {
  @Input('appDisableable') disabled = false;

  @HostBinding('class.disabled')
  get isDisabled(): boolean {
    return this.disabled;
  }

  @HostBinding('attr.aria-disabled')
  get ariaDisabled(): string {
    return this.disabled ? 'true' : 'false';
  }
}

@Directive({ selector: '[appHoverable]' })
export class HoverableDirective {
  @Output() hoverChange = new EventEmitter<boolean>();

  @HostListener('mouseenter')
  onEnter(): void {
    this.hoverChange.emit(true);
  }

  @HostListener('mouseleave')
  onLeave(): void {
    this.hoverChange.emit(false);
  }
}

// Usage:
// <button appFocusable [appDisableable]="disabled" appHoverable (hoverChange)="onHover($event)">
//   Click me
// </button>
```
