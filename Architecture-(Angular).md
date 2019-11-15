# Work in progress..
- app
  - core
    - guards
    - interceptors
    - models
    - services
      - auth
      - http
      - storage
    - core.module.ts [import only in root module (app.module), see below for code check]
  - features
    - home
      - components
      - pages
      - home-routing.module.ts
      - home.module.ts
    - admin
      - components
      - pages
      - admin-routing.module.ts
      - admin.module.ts
  - shared
    - components [footer, header etc.]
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
- environments
- theme
- \_variables.scss
- global.scss
- index.html


```typescript
// Only import in root module
@NgModule({})
export class CoreModule { 
 
  constructor(@Optional() @SkipSelf() core:CoreModule ){
    if (core) {
        throw new Error("You should import core module only in the root module")
    }
  }
}
```

**REFERENCES**
- [choosing-a-highly-scalable-folder-structure-in-angular-d987de65ec7](https://itnext.io/choosing-a-highly-scalable-folder-structure-in-angular-d987de65ec7)
- [Talk about architecture](https://itnext.io/planning-the-architecture-of-your-angular-app-a4840bfec13b)
- [Best practices talk](https://itnext.io/best-practices-in-angular-a8926fa02ae2)
- [Angular Folder Structure](https://www.tektutorialshub.com/angular/angular-folder-structure-best-practices/)

