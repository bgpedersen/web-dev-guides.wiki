* [Custom theme](#custom-theme)

# Custom theme
Create styles structure as in the architect page. 
styles
 - main.scss (import themes/my-thene.scss)
   - themes
     - my-theme (_my-theme.scss, _palette.scss, _typography.scss, theme_scss)

_my-theme.scss
```scss
@import "~@angular/material/theming";

$manager-primary: mat-palette($md-mytheme-primary);
$manager-accent: mat-palette($md-mytheme-accent);
$manager-warn: mat-palette($md-mytheme-warn);
```

_palette.scss
```scss
// Custom material theme palette

// Generated with http://mcg.mbitson.com/#!?manager=%230f1c25&themename=manager
// Can also us https://material.io/inline-tools/color/
$md-mytheme-primary: (
  50: #dadada,
  100: #b7bbbe,
  200: #878e92,
  300: #576066,
  400: #333e46,
  500: #0f1c25,
  600: #0d1921,
  700: #0b141b,
  800: #081116,
  900: #04090d,
  A100: #ffffff,
  A200: #1ea5ff,
  A400: #008cea,
  A700: #007dd0,
  contrast: (
    50: #000000,
    100: #000000,
    200: #000000,
    300: #ffffff,
    400: #ffffff,
    500: #ffffff,
    600: #ffffff,
    700: #ffffff,
    800: #ffffff,
    900: #ffffff,
    A100: #000000,
    A200: #000000,
    A400: #ffffff,
    A700: #ffffff
  )
);

$md-mytheme-accent: (
  50: #e5f5ec,
  100: #bee7d0,
  200: #93d7b0,
  300: #68c690,
  400: #47ba79,
  500: #27ae61,
  600: #23a759,
  700: #1d9d4f,
  800: #179445,
  900: #0e8433,
  A100: #b5ffc9,
  A200: #82ffa4,
  A400: #4fff7f,
  A700: #36ff6d,
  contrast: (
    50: #000000,
    100: #000000,
    200: #000000,
    300: #000000,
    400: #000000,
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

$md-mytheme-warn: (
  50: #ffe0e0,
  100: #ffb3b3,
  200: #ff8080,
  300: #ff4d4d,
  400: #ff2626,
  500: #ff0000,
  600: #ff0000,
  700: #ff0000,
  800: #ff0000,
  900: #ff0000,
  A100: #ffffff,
  A200: #fff2f2,
  A400: #ffbfbf,
  A700: #ffa6a6,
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
```

_typography.scss
```scss
@import "~@angular/material/theming";

// Define a custom typography config that overrides the font-family as well as the
// `headlines` and `body-1` levels.
$custom-typography: mat-typography-config(
  $font-family: "Arial"
);

```