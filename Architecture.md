# Best practice Angular 8 file architecture that scales well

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
    - heroes
      - components [pure presentation components, get data from page attributes and services via rxjs]
      - pages [routed components, get data from services, send to components via attributes or services via rxjs]
      - services [if only used in this feature]
      - models [if only used in this feature]
      - heroes-routing.module.ts
      - heroes.module.ts (lazy loaded with loadChildren import into app-routing.module.ts)
  - shared
    - components [shared-footer, shared-header...] (keep shared name, to define area when used)
    - directives
    - pipes
    - validators
    - shared.modules.ts [import and export CommonModule, FormsModule .., never import services, import shared module in feature modules]
  - app-routing.module.ts
  - app.component.html (should only contain <router-outlet></router-outlet>)
  - app.module.ts
- styles
  - abstracts (_mixins.scss, _variables.scss, _functions.scss ..)
  - base (_reset.scss, _fonts.scss ..)
  - overwrites (_fonts.scss, _reset.scss (I use Meyers https://www.npmjs.com/package/reset-css imported in this file))
  - themes (theme.scss, imports angular material theme, files from my-theme folder, and sets up custom material theme)
    - my-theme (_palette.scss, _my-theme.scss, _typography.scss)
  - main.scss (only import the partials in this file, nothing else)
- assets
  - fonts
  - i18n
  - icon
  - images

...

# Hints
* Style path: in angular.json, set styles to "src/styles/main.scss" and stylePreprocessorOptions to "includePaths": ["src/styles"] so you can @import starting from styles dir. I found that the autocomplete stopped working with this solution.
* Scaffold new lazy loaded module with `ng g m features/my-feature --routing --route my-feature --module app.module -d`. If you want to follow the pages structure or add components to this feature, delete the component html,scss,ts parts from the module, routing folder and run `ng g c features/my-feature/dashboard --module my-feature.module -d`.


**REFERENCES**
- [Choosing the right file structure for angular in 2020](https://itnext.io/choosing-the-right-file-structure-for-angular-in-2020-and-beyond-a53a71f7eb05)
- [Planning the Architecture of your Angular App, feb. 2019](https://itnext.io/planning-the-architecture-of-your-angular-app-a4840bfec13b)
- [Structuring your sass projects](https://itnext.io/structuring-your-sass-projects-c8d41fa55ed4)
- [Best practices talk](https://itnext.io/best-practices-in-angular-a8926fa02ae2)

