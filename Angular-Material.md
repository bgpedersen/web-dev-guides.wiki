# Material icons
[Material Icons](https://material.io/resources/icons/?style=baseline)

# Custom theme

You can choose from existing material's palettes [material color selector](https://material.io/resources/color/) and use from there. 

You can also use your own color, and generate a palette from that. To generate a palette, you can use [material color tool](https://material.io/inline-tools/color/) to generate all the shades from your chosen color and then manually make your palette from that or easier using auto script page generator [mcg.mbitson palette generator](http://mcg.mbitson.com/)

When you have your palette, insert it to your main.scss to generate the theme:
```
// Custom Theming for Angular Material
// For more information: https://material.angular.io/guide/theming
@import '~@angular/material/theming';
// Plus imports for other components in your app.

// Include the common styles for Angular Material. We include this here so that you only
// have to load a single css file for Angular Material in your app.
// Be sure that you only ever include this mixin once!
@include mat-core();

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

// Define the palettes for your theme using the Material Design palettes available in palette.scss
// (imported above). For each palette, you can optionally specify a default, lighter, and darker
// hue. Available color palettes: https://material.io/design/color/
$profile-image-creator-primary: mat-palette($md-custom-primary);
$profile-image-creator-accent: mat-palette($mat-cyan, 800);

// The warn palette is optional (defaults to red).
$profile-image-creator-warn: mat-palette($mat-red);

// Create the theme object (a Sass map containing all of the palettes).
$profile-image-creator-theme: mat-light-theme(
  $profile-image-creator-primary,
  $profile-image-creator-accent,
  $profile-image-creator-warn
);

// Include theme styles for core and each component used in your app.
// Alternatively, you can import and @include the theme mixins for each component
// that you are using.
@include angular-material-theme($profile-image-creator-theme);

```
# Typography
To override typography, insert these lines in bottom of your main.scss
```scss
// Define a custom typography config that overrides the font-family as well as the
// `headlines` and `body-1` levels.
$custom-typography: mat-typography-config(
  $font-family: 'Montserrat'
);
// Override typography for all Angular Material, including mat-base-typography and all components.
@include angular-material-typography($custom-typography);

// Override the typography in the core CSS.
@include mat-core($custom-typography);
```