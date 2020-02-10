# Transloco
* [transloco](https://netbasal.gitbook.io/transloco/)
* [comparison-to-other-libraries](https://netbasal.gitbook.io/transloco/comparison-to-other-libraries)


# ngx-translate
**!!! ngx-translate is not actively maintained anymore, so alternative is transloco or angular i18n. Key differences are that Transloco runs at runtime while Angular i18n compiles a project per language - [ngx-translate depcrecated](https://github.com/ngx-translate/core/issues/783) !!!**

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

