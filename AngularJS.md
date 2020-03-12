## Contents
* [i18n (internationalization)](#i18n-internationalization)
  * [Angular Translate](#angular-translate)
  * [Webpack Angular Translate](#webpack-angular-translate)

**Web guides**

## i18n (internationalization)
### Angular-Translate

**References**

* [Angular Translate](https://angular-translate.github.io/docs/#/guide)
* [Web interface for comparing and translating 2 json files](http://mrhieu.github.io/ngTranslateEditor/#/)

**HTML examples**

```html
<!-- Best solution for simple translations, with no watch overhead -->
<ANY translate="TRANSLATION_ID"></ANY>
<ANY translate>TRANSLATION_ID</ANY>

<!-- It is possible to use scope variables, but should be avoided because of watch overhead -->
<ANY translate>{{languageToBeInterpolated}} test</ANY>
<ANY translate="{{languageToBeInterpolated}}"></ANY>

<!-- As attribute -->
<ANY placeholder="{{'TRANSLATION_ID' | translate }}">
</ANY>

<!-- As directive attribute -->
<ANY uib-tooltip-html="'{{
  'notifications.notification_profile_info'
  | translate
}}'">
</ANY>

<!-- As directive attribute with value -->
<ANY uib-tooltip-html="'{{
  'planner.amount_overdue_tasks'
  | translate:{amount:entity.overDueTasks.length} 
}}'">
</ANY>

<!-- Using variables -->
<ANY translate="TRANSLATION_ID"
     translate-values='{ username: "PascalPrect"}'>
</ANY>

<ANY translate="TRANSLATION_ID"
     translate-value-username='{ someScopeObject.username }'>
</ANY>

<!-- IMPORTANT the value name can't be camelCase. So translate-value-titleName would not work. -->
<ANY translate="TRANSLATION_ID"
     translate-value-title="{{ someScopeObject.title | translate }}">
</ANY>
```

**JS Examples**

It is possible to send (also dynamic) translate keys to the html, and then translate them though the html. This way is preferred to avoid using the async js service '$translate'.

```javascript
//With the service
let translation = await $translate('TRANSLATION_ID');
Flash.create(
  'success',
  `<span>${translation}</span>
);

//Without the service (Use from inside JS or send the key to HTML).
Flash.create(
  'success',
  '<span translate="TRANSLATION_ID"></span>'
);
```

Example of using variable translation key from within translation file. This should not be done, because it can be translated from HTML using the pipe, inside a value attribue:

```json
"category_in_use_by": "Kategorien er i brug af {{ repeatItemsCount }} <span class=\"lowercase\">{{ typePlural | translate }}</span>."
```

Using an array of translations and the service
```javascript
let translations = await $translate(['TRANSLATION_ID1',
  'TRANSLATION_ID2',
  'TRANSLATION_ID3'
])
let tTitle = translations['TRANSLATION_ID1'];
let tCancel = translations['TRANSLATION_ID2'];
let tOk = translations['TRANSLATION_ID3'];
```

### Webpack Angular Translate
**References
* [Webpack Angular Translate](https://github.com/MichaReiser/webpack-angular-translate)**

Automatic retrieve and build translation file using Webpack Angular Translate

It's seems like a good idea, but there are way too many hurdles and quirks.
* The plugin doesn't work with generics/variables, so in order to get around this, you need to trick webpack into copy/write/ignore etc. the translation file to not go into loops, caching, deleting the translation file, but even then it 
doesn't work as expected.
* Dynamic ID keys in HTML files needs to be registered in the JS file. This creates quite a lot of clunky translations that may exists in many js files.
* Translation files are written as indline dotted lines, unordered. This needs a parser if a human needs to work with it.
* Default translations needs to only be declared once, or always the same everywhere.
