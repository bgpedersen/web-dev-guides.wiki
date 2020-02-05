* [Visually easy web overview guide](#visually-easy-web-overview-guide)
* [Content overflowing your grid container/viewport](#content-overflowing-your-grid-containerviewport-)

# Visually easy web overview guide
[Grid Malven - CSS Grid visual web guide](http://grid.malven.co/)

# Content overflowing your grid container/viewport ?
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

Read more: [Preventing a grid blowout](https://css-tricks.com/preventing-a-grid-blowout/)