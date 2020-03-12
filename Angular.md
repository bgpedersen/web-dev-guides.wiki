## Contents
* [Best practice Angular 9 file architecture that scales well](#best-practice-angular-9-file-architecture-that-scales-well)
* [SCSS relative import fix to avoid relative hell](#scss-relative-import-fix-to-avoid-relative-hell)
* [Scaffolding lazy loaded modules](#scaffolding-lazy-loaded-modules)
* [i18n Internationalization](#i18n-internationalization)
   * [Transloco](#transloco)
   * [ngx-translate](#ngx-translate)
* [Testing](#testing)
* [Analyze your bundle with webpack analyzer](#analyze-your-bundle-with-webpack-analyzer)

**Web guides**
* [Upgrade Angular guide](https://update.angular.io/)
* [6 ways to unsubscribe from observables in angular](https://blog.bitsrc.io/6-ways-to-unsubscribe-from-observables-in-angular-ab912819a78f)
* [Refactoring angular apps to reactive architecture](https://christianlydemann.com/refactoring-angular-apps-to-reactive-architecture/)
* [Personalize your angular build with webpack](https://dzone.com/articles/personalize-your-angular-build-with-webpack)
* [How to share styles between Angular Components](https://dev.to/michaeljota/how-to-share-styles-between-angular-components-nhm)

## Best practice Angular 9 file architecture that scales well

- app
  - core
    - guards
    - interceptors
    - models
    - services [self-provide in root, hence no need for a CoreModule]
      - auth
      - http
      - storage
  - features
    - my-feature
      - components [pure presentation components, get data from page attributes or service]
      - pages [routed components, get data from services, send to components via attributes or service]
      - services [if only used in this feature]
      - models [if only used in this feature]
      - my-feature-routing.module.ts
      - my-feature.module.ts (lazy loaded with loadChildren import into app-routing.module.ts)
  - shared
    - components [shared-footer, shared-header...] (prefix shared name, to define area when used)
    - directives
    - pipes
    - validators
    - shared.modules.ts [import and export CommonModule, FormsModule, MatModules etc., import shared module in feature modules]
  - app-routing.module.ts
  - app.component.html (should only contain <router-outlet></router-outlet>)
  - app.module.ts
- styles
  - abstracts (_mixins.scss, _variables.scss, _functions.scss ..)
  - base (_reset.scss, _fonts.scss ..)
  - themes (theme.scss, imports angular material theme, files from my-theme folder, and sets up custom material theme)
    - my-theme (_palette.scss, _my-theme.scss, _typography.scss)
  - main.scss (only import the partials in this file, nothing else)
- assets
  - fonts
  - i18n
  - icon
  - images

## SCSS relative import fix to avoid relative hell
Just be aware, that the intellisense autocomplete doesn't work with this solution.

Insert stylePreprocessorOptions to your angular.json under options for your build:
```
"options": {
            "outputPath": "dist/profile-image-creator",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "tsconfig.app.json",
            "aot": true,
            "assets": ["src/favicon.ico", "src/assets"],
            "styles": ["src/styles/main.scss"],
            "stylePreprocessorOptions": {
              "includePaths": ["src/styles"]
            },
            "scripts": []
          },
```
and then reference your styles/abstracts/_variables.scss like this `@import 'abstracts/variables';`

## Scaffolding lazy loaded modules
Scaffold new lazy loaded module with `ng g m features/my-feature --routing --route my-feature --module app.module -d`. If you want to follow the pages structure or add components to this feature, delete the component html,scss,ts parts from the module, routing folder and run `ng g c features/my-feature/dashboard --module my-feature.module -d`.

## i18n (internationalization)
### Transloco
* [transloco](https://netbasal.gitbook.io/transloco/)
* [comparison-to-other-libraries](https://netbasal.gitbook.io/transloco/comparison-to-other-libraries)

### ngx-translate
**ngx-translate is not actively maintained anymore, so alternative is transloco or angular i18n. Key differences are that Transloco runs at runtime while Angular i18n compiles a project per language - [ngx-translate issue thread](https://github.com/ngx-translate/core/issues/783)**

- [Github library](https://github.com/ngx-translate/core)
- [Tutorial 1](https://www.codeandweb.com/blog/2019/06/06/how-to-translate-your-angular8-app-with-ngx-translate)
- [Tutorial 2](https://ionicframework.com/docs/v3/developer-resources/ng2-translate/)

JSON translation file example da.json:
```json
{
  "login": {
    "email": "This is your email {{email}}"
  }
}
```

HTML examples
```html
<!-- As content key -->
<ANY translate>
  login.email
</ANY>

<!-- As content key with params -->
<ANY translate [translateParams]="{email: 'world'}">
  login.email
</ANY>

<!-- If translation contains html markup -->
<ANY [innerHTML]="'login.email' | translate">
</ANY>

<!-- As an attributes -->
<ANY
  [attr.placeholder]="'login.email' | translate"
></ANY>
```

TS example using the observable
```typescript
this.translateService
  .get(['global.chooseResident', 'global.cancel'])
  .pipe(take(1))
  .subscribe(async tValues => {
    let tChooseResident = tValues['global.chooseResident'];
    let tCancel = tValues['global.cancel'];
  });
```

## Testing

_With fast headless browser for CI/DI (to test in same environment as users, instead of direct nodeJS)_

**Official, also includes CircleCI setup**

* [Official Angular Testing](https://angular.io/guide/testing)

**Angular testing examples**
* [Angular testing with examples](https://medium.com/@bencabanes/angular-component-testing-with-examples-7c52b2b7035e)
* [Angular unit test in CI](https://www.codementor.io/@dzhuneyt/how-to-run-angular-unit-tests-in-ci-10304lgzis)
* [Angular testing tips and tricks](https://itnext.io/angular-testing-tips-and-tricks-6c1e21a7cf65)


**(PS don't use the PhantomJS part, it's deprecated)**

* [Angular Testing CI](https://blog.angulartraining.com/how-to-running-angular-tests-on-continuous-integration-servers-ad492219c08c)

## Analyze your bundle with webpack analyzer 
* Install analyzer `npm install webpack-bundle-analyzer --save-dev`
* modify your package.json scripts section with `"analyze": "ng build --prod --stats-json && webpack-bundle-analyzer dist/profile-image-creator/stats-es2015.json"`
* npm run analyze

Replace `/profile-image-creator/` with your project name. 

**Reading the bundle output**

* stat

This is the "input" size of your files, before any transformations like minification.
It is called "stat size" because it's obtained from Webpack's stats object.

* parsed

This is the "output" size of your files. If you're using a Webpack plugin such as Uglify, then this value will reflect the minified size of your code.

* gzip

This is the size of running the parsed bundles/modules through gzip compression.

**References**
* [Webpack bundle analyzer](https://www.npmjs.com/package/webpack-bundle-analyzer)
