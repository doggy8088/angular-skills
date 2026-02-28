---
name: angular-directives
description: Create Angular 10 attribute and structural directives using @Input, Renderer2, HostBinding, HostListener, TemplateRef, and ViewContainerRef.
---

# Angular Directives (Angular 10)

Build reusable behavior with Angular 10 attribute and structural directives.

## Attribute Directive Example

```typescript
@Directive({
  selector: '[appHighlight]'
})
export class HighlightDirective implements OnChanges {
  @Input('appHighlight') color = 'yellow';

  constructor(private el: ElementRef<HTMLElement>, private renderer: Renderer2) {}

  ngOnChanges(): void {
    this.renderer.setStyle(this.el.nativeElement, 'backgroundColor', this.color || 'yellow');
  }
}
```

## HostBinding and HostListener

```typescript
@Directive({
  selector: '[appHoverClass]'
})
export class HoverClassDirective {
  @Input('appHoverClass') hoverClass = 'is-hovered';

  @HostBinding('class') hostClass = '';

  @HostListener('mouseenter')
  onMouseEnter(): void {
    this.hostClass = this.hoverClass;
  }

  @HostListener('mouseleave')
  onMouseLeave(): void {
    this.hostClass = '';
  }
}
```

## Click Outside Directive

```typescript
@Directive({
  selector: '[appClickOutside]'
})
export class ClickOutsideDirective {
  @Output() appClickOutside = new EventEmitter<void>();

  constructor(private el: ElementRef<HTMLElement>) {}

  @HostListener('document:click', ['$event'])
  onDocumentClick(event: MouseEvent): void {
    if (!this.el.nativeElement.contains(event.target as Node)) {
      this.appClickOutside.emit();
    }
  }
}
```

## Structural Directive

```typescript
@Directive({
  selector: '[appIfRole]'
})
export class IfRoleDirective implements OnChanges {
  @Input('appIfRole') requiredRole = '';

  private hasView = false;

  constructor(
    private templateRef: TemplateRef<any>,
    private viewContainer: ViewContainerRef,
    private authService: AuthService
  ) {}

  ngOnChanges(): void {
    const allowed = this.authService.hasRole(this.requiredRole);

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

## Module Registration

```typescript
@NgModule({
  declarations: [
    HighlightDirective,
    HoverClassDirective,
    ClickOutsideDirective,
    IfRoleDirective
  ],
  exports: [
    HighlightDirective,
    HoverClassDirective,
    ClickOutsideDirective,
    IfRoleDirective
  ]
})
export class SharedDirectivesModule {}
```
