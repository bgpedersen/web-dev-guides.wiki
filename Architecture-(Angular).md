# Work in progress..
- app
  - core
    - guards
    - interceptors
    - sdk
      - base-http
      - http
      - models
      - sdk.module.ts
    - services
    - core.module.ts
  - modules
    - home
      - components
      - pages
      - home-routing.module.ts
      - home.module.ts
    - login
      - components
      - pages
      - login-routing.module.ts
      - login.module.ts
  - shared
    - components
    - directives
    - pipes
    - validators
    - shared.modules.ts
  - app-routing.module.ts
  - app.component.html
  - app.module.ts
- assets
  - fonts
  - i18n
  - icon
  - images
- environments
- theme
- \_variables.scss
- global.scss
- index.html

**REFERENCES**
- [choosing-a-highly-scalable-folder-structure-in-angular-d987de65ec7](https://itnext.io/choosing-a-highly-scalable-folder-structure-in-angular-d987de65ec7)
- [Talk about architecture](https://itnext.io/planning-the-architecture-of-your-angular-app-a4840bfec13b)
- [Best practices talk](https://itnext.io/best-practices-in-angular-a8926fa02ae2)

***

[Angular Folder Structure](https://www.tektutorialshub.com/angular/angular-folder-structure-best-practices/)
- ├── src
- │   ├── app
- │   │   ├── admin 
- │   │   │   ├── components
- │   │   │   │   ├── shared.component.ts
- │   │   │   ├── directives
- │   │   │   │   ├── first.directive.ts
- │   │   │   │   ├── another.directive.ts
- │   │   │   ├── pages
- │   │   │   │   ├── dashboard
- │   │   │   │   │   ├── dashboard.component.ts
- │   │   │   │   ├── rights
- │   │   │   │   │   ├── rights.component.ts
- │   │   │   │   ├── user
- │   │   │   │   │   ├── user.component.ts
- │   │   │   │   ├── admin.component.ts
- │   │   │   │   ├── admin.component.html
- │   │   │   │   ├── admin.component.css
- │   │   │   │   ├── index.ts
- │   │   │   ├── pipes
- │   │   │   │   ├── first.pipe.ts
- │   │   │   │   ├── another.pipe.ts
- │   │   │   ├── admin.module.ts
- │   │   │   ├── admin.routing.module.ts
- │   │   │   ├── index.ts 

