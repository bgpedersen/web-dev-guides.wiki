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
      - components [pure presentation components, get data from page attributes]
      - pages [routed components, get data from services, send to components via attributes]
      - services [if only used in this feature]
      - models [if only used in this feature]
      - heroes-routing.module.ts
      - heroes.module.ts (lazy loaded with loadChildren into app-routing.module.ts)
  - shared
    - components [shared-footer, shared-header...] (keep shared name, to define area when used)
    - directives
    - pipes
    - validators
    - shared.modules.ts [require CommonModule, FormsModule etc.]
  - app-routing.module.ts
  - app.component.html
  - app.module.ts
- styles
  - abstracts (_mixins.scss, _variables.scss, _functions.scss ..)
  - base (_reset.scss, _typography.scss ..)
  - themes (_dark.scss, _light.scss ..)
  - main.scss (only import the partials in this file, nothing else)
- assets
  - fonts
  - i18n
  - icon
  - images

...

angular.json (set styles to "src/styles/main.scss" and stylePreprocessorOptions to "includePaths": ["src/styles"] so you can @import starting from styles dir.) 


**REFERENCES**
- [Planning the Architecture of your Angular App, feb. 2019](https://itnext.io/planning-the-architecture-of-your-angular-app-a4840bfec13b)
- [Structuring your sass projects](https://itnext.io/structuring-your-sass-projects-c8d41fa55ed4)
- [Best practices talk](https://itnext.io/best-practices-in-angular-a8926fa02ae2)

