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
    - heroes
      - components [pure presentation components, get data from page attributes]
      - pages [routed components, get data from services, send to components via attributes]
      - services [if only used in this feature]
      - models [if only used in this feature]
      - home-routing.module.ts
      - home.module.ts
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

