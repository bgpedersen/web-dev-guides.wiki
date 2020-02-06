# Scroll in elements
Set overflow: hidden on body, to stop scroll set on body.
```css
body {
  overflow: hidden;
}
```
Add `overflow: auto` on parent element of the element that should have scroll. If using angular components, use :host to set overflow on the host div:
```scss
:host {
  overflow: auto;
}

.container {
  height: 5000px;
}
```