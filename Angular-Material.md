# Material icons
To use Material icons, import (and export) `MatIconModule`

shared.module.ts
```typescript
import { CommonModule } from '@angular/common';
import { NgModule } from '@angular/core';
import { MatIconModule } from '@angular/material/icon';

import { SharedFooterComponent } from './components/shared-footer/shared-footer.component';
import { SharedHeaderComponent } from './components/shared-header/shared-header.component';

@NgModule({
  declarations: [SharedHeaderComponent, SharedFooterComponent],
  imports: [CommonModule, MatIconModule],
  exports: [SharedHeaderComponent, SharedFooterComponent, MatIconModule]
})
export class SharedModule {}
```
Insert in HTML `<mat-icon>cloud_download</mat-icon>` with the name picked from [Material Icons](https://material.io/resources/icons)

References
* [Angular Material Icons](https://material.angular.io/components/icon/overview)

# Custom theme
Choose from existing material's palettes [material color selector](https://material.io/resources/color/) or use [material color tool](https://material.io/inline-tools/color/) or easier using auto script page generator [mcg.mbitson palette generator](http://mcg.mbitson.com/)

When you have your palette, insert the load only once needed logic to main.scss, and the variables seperated, so they can be imported elsewhere (remove the custom typography part out, if you want):

main.scss:
```
@import '~@angular/material/theming';
@import 'abstracts/variables';

$custom-typography: mat-typography-config(
  $font-family: 'Montserrat'
);
@include angular-material-typography($custom-typography);
@include mat-core($custom-typography);
@include angular-material-theme($theme);
```
_variables.scss:
```
@import '~@angular/material/theming';

$md-custom-primary: (
  50: #e0f2f1,
  100: #b3e0db,
  200: #80cbc4,
  300: #4db6ac,
  400: #26a69a,
  500: #009688,
  600: #008e80,
  700: #008375,
  800: #00796b,
  900: #006858,
  A100: #97ffec,
  A200: #64ffe3,
  A400: #31ffda,
  A700: #18ffd5,
  contrast: (
    50: #000000,
    100: #000000,
    200: #000000,
    300: #000000,
    400: #ffffff,
    500: #ffffff,
    600: #ffffff,
    700: #ffffff,
    800: #ffffff,
    900: #ffffff,
    A100: #000000,
    A200: #000000,
    A400: #000000,
    A700: #000000
  )
);

// Create the theme object (a Sass map containing all of the palettes).
$theme: mat-light-theme(
  mat-palette($md-custom-primary),
  mat-palette($mat-cyan, 800),
  mat-palette($mat-red)
);
$theme: mat-dark-theme(
  mat-palette($md-custom-primary),
  mat-palette($mat-cyan, 800),
  mat-palette($mat-red)
);

// Variables to access in all project
$primary: map-get($theme, primary);
$accent: map-get($theme, accent);
$warn: map-get($theme, warn);
$background: map-get($theme, background);
$foreground: map-get($theme, foreground);

$color-white: #fff;
$color-black: #000;
```

Using the palette and your own variables like so
```
footer {
  background-color: mat-color($primary, 500);
  color: $color-white;
}

```
**References**
* https://ajonp.com/courses/angularmaterial/angular-material-theming/
* https://blog.thoughtram.io/angular/2017/05/23/custom-themes-with-angular-material.html
* https://material.angular.io/guide/theming-your-components
* https://medium.com/@tomastrajan/the-complete-guide-to-angular-material-themes-4d165a9d24d1
* https://medium.com/@aleixsuau/how-to-use-angular-material-2-sass-variables-in-your-components-76ce0203f126