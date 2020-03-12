## Contents
* [Best practice Angular 9 file architecture that scales well](#best-practice-angular-9-file-architecture-that-scales-well)
* [SCSS relative import fix to avoid relative hell](#scss-relative-import-fix-to-avoid-relative-hell)
* [Scaffolding lazy loaded modules](#scaffolding-lazy-loaded-modules)

**Web guides**
* [Upgrade Angular guide](https://update.angular.io/)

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
Style path: in angular.json, set styles to "src/styles/main.scss" and stylePreprocessorOptions to "includePaths": ["src/styles"] so you can @import starting from styles dir. Just be aware, that the intellisense autocomplete doesn't work with this solution.

## Scaffolding lazy loaded modules
Scaffold new lazy loaded module with `ng g m features/my-feature --routing --route my-feature --module app.module -d`. If you want to follow the pages structure or add components to this feature, delete the component html,scss,ts parts from the module, routing folder and run `ng g c features/my-feature/dashboard --module my-feature.module -d`.
