## Contents
* [CSS GRID](#css-grid)
  * [Web guides](#web-guide)
  * [Prevent content overflow grid container](#prevent-content-overflow-grid-container)

## CSS GRID

### Web guides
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
