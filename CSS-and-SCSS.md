## Contents
* [CSS GRID](#css-grid)
  * [Prevent content overflow grid container](#prevent-content-overflow-grid-container)
* [Reset and normalize](#reset-and-normalize)
* [SCSS Architecture](#scss-architecture)
* [Media queries](#media-queries)
* [Control scroll in elements](#control-scroll-in-elements)

## CSS GRID
**Guides**
* [Grid Malven - CSS Grid visual web guide](http://grid.malven.co/)
* [Preventing a grid blowout](https://css-tricks.com/preventing-a-grid-blowout/)

### Prevent content overflow grid container
Fix by using `max-width: 100%;` and `overflow: hidden;` on your child elements. Example:
```css
#imgEditContainer {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  column-gap: 5px;
  justify-items: center;
}

.img {
  max-width: 100%;
  max-height: 100%;
  overflow: hidden;
}
```

## Reset and normalize
Easy reset using [reset-css](https://www.npmjs.com/package/reset-css). Install `npm install reset-css --save`and import `@import '~reset-css';`

## SCSS architecture
**Guides**
* [Structuring your sass projects](https://itnext.io/structuring-your-sass-projects-c8d41fa55ed4)

## Media queries
**Guides**
* [Writing media-queries with sass mixins](https://itnext.io/writing-media-queries-with-sass-mixins-3ea591ea3ea4)

## Control scroll in elements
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
