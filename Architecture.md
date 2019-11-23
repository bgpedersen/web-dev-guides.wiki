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
      - heroes.module.ts
  - shared
    - components [footer, header, calendar, dropdowns etc.]
    - directives
    - pipes
    - validators
    - shared.modules.ts [require CommonModule, FormsModule etc.]
  - app-routing.module.ts
  - app.component.html
  - app.module.ts
- assets
  - fonts
  - i18n
  - icon
  - images


**REFERENCES**
- [Planning the Architecture of your Angular App, feb. 2019](https://itnext.io/planning-the-architecture-of-your-angular-app-a4840bfec13b)
- [Best practices talk](https://itnext.io/best-practices-in-angular-a8926fa02ae2)
[Structuring your sass projects](https://itnext.io/structuring-your-sass-projects-c8d41fa55ed4)
