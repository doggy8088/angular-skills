---
name: angular-directives
description: Create Angular 12 directives with @Input/@Output, lifecycle hooks, TemplateRef/ViewContainerRef, and NgModule-based composition.
---

# Angular Directives

Create custom directives for reusable DOM behavior in Angular 12.

## Attribute Directives

Modify the appearance or behavior of an element:

```typescript
import { Directive, ElementRef, Input, OnChanges, Renderer2, SimpleChanges } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
})
export class HighlightDirective implements OnChanges {
  @Input('appHighlight') color = 'yellow';

  constructor(private el: ElementRef<HTMLElement>, private renderer: Renderer2) {}

  ngOnChanges(changes: SimpleChanges): void {
    if (changes.color) {
      this.renderer.setStyle(this.el.nativeElement, 'backgroundColor', this.color || 'yellow');
    }
  }
}

// Usage: <p appHighlight="lightblue">Highlighted text</p>
// Usage: <p appHighlight>Default yellow highlight</p>
```

### Using HostBinding and HostListener

```typescript
import { Directive, HostBinding, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[appTooltip]',
})
export class TooltipDirective {
  @Input('appTooltip') text = '';
  @Input() position: 'top' | 'bottom' | 'left' | 'right' = 'top';

  @HostBinding('attr.aria-label') get ariaLabel(): string {
    return this.text;
  }

  @HostListener('mouseenter')
  onMouseEnter(): void {
    // show tooltip element
  }

  @HostListener('mouseleave')
  onMouseLeave(): void {
    // hide tooltip element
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

  @HostBinding('class.btn') baseClass = true;
  @HostBinding('class.btn-primary') get isPrimary(): boolean { return this.variant === 'primary'; }
  @HostBinding('class.btn-secondary') get isSecondary(): boolean { return this.variant === 'secondary'; }
  @HostBinding('class.btn-sm') get isSmall(): boolean { return this.size === 'small'; }
  @HostBinding('class.btn-lg') get isLarge(): boolean { return this.size === 'large'; }
  @HostBinding('class.disabled') get isDisabled(): boolean { return this.disabled; }
  @HostBinding('attr.disabled') get disabledAttr(): '' | null { return this.disabled ? '' : null; }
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

Use structural directives for reusable rendering logic with `*` syntax.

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

  constructor(private templateRef: TemplateRef<any>, private viewContainer: ViewContainerRef) {}

  ngOnInit(): void {
    const container = typeof this.target === 'string'
      ? document.querySelector(this.target)
      : this.target;

    if (container instanceof HTMLElement) {
      this.viewRef = this.viewContainer.createEmbeddedView(this.templateRef);
      this.viewRef.rootNodes.forEach(node => container.appendChild(node));
    }
  }

  ngOnDestroy(): void {
    this.viewRef?.destroy();
  }
}

// Usage:
// <div *appPortal="'body'">
//   <div class="modal">Modal content</div>
// </div>
```

### Lazy Render Directive

Render template once when a condition becomes true:

```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appLazyRender]',
})
export class LazyRenderDirective {
  private rendered = false;

  @Input('appLazyRender')
  set condition(value: boolean) {
    if (value && !this.rendered) {
      this.viewContainer.createEmbeddedView(this.templateRef);
      this.rendered = true;
    }
  }

  constructor(private templateRef: TemplateRef<any>, private viewContainer: ViewContainerRef) {}
}

// Usage:
// <div *appLazyRender="activeTab === 'reports'">
//   <app-heavy-reports></app-heavy-reports>
// </div>
```

### Template Outlet with Context

```typescript
import { Directive, EmbeddedViewRef, Input, OnChanges, SimpleChanges, TemplateRef, ViewContainerRef } from '@angular/core';

interface TemplateContext<T> {
  $implicit: T;
  item: T;
  index: number;
}

@Directive({
  selector: '[appTemplateOutlet]',
})
export class TemplateOutletDirective<T> implements OnChanges {
  @Input('appTemplateOutlet') template!: TemplateRef<TemplateContext<T>>;
  @Input('appTemplateOutletContext') context!: T;
  @Input('appTemplateOutletIndex') index = 0;

  private currentView: EmbeddedViewRef<TemplateContext<T>> | null = null;

  constructor(private viewContainer: ViewContainerRef) {}

  ngOnChanges(changes: SimpleChanges): void {
    if (!this.template) {
      return;
    }

    if (!this.currentView || changes.template) {
      this.viewContainer.clear();
      this.currentView = this.viewContainer.createEmbeddedView(this.template, {
        $implicit: this.context,
        item: this.context,
        index: this.index,
      });
      return;
    }

    this.currentView.context.$implicit = this.context;
    this.currentView.context.item = this.context;
    this.currentView.context.index = this.index;
    this.currentView.detectChanges();
  }
}

// Usage:
// <ng-template #itemTemplate let-item let-i="index">
//   <div>{{ i }}: {{ item.name }}</div>
// </ng-template>
// <ng-container
//   *appTemplateOutlet="itemTemplate; context: item; index: i">
// </ng-container>
```

## Directive Composition

Compose behaviors by combining directives and shared services.

```typescript
import { Directive, HostBinding, HostListener, Injectable, Input } from '@angular/core';

@Injectable()
export class ButtonStateService {
  disabled = false;
}

@Directive({
  selector: '[focusable]',
})
export class FocusableDirective {
  @HostBinding('attr.tabindex') tabIndex = 0;
  @HostBinding('class.focused') isFocused = false;

  @HostListener('focus') onFocus(): void { this.isFocused = true; }
  @HostListener('blur') onBlur(): void { this.isFocused = false; }
}

@Directive({
  selector: '[disableable]',
  providers: [ButtonStateService],
})
export class DisableableDirective {
  @Input() set disableable(value: boolean) {
    this.state.disabled = value;
  }

  @HostBinding('class.disabled') get isDisabled(): boolean {
    return this.state.disabled;
  }

  constructor(private state: ButtonStateService) {}
}

// Usage:
// <button focusable [disableable]="isSaving">Save</button>
```

For Angular 12 details, see [Structural Directives](https://v12.angular.io/guide/structural-directives).

