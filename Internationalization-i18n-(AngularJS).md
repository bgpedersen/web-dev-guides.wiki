# Angular-Translate ( library )

* Officiel dokumentaion over alle API'erne og guides: [guide](https://angular-translate.github.io/docs/#/guide)
* [Web interface for comparing and translating 2 json files](http://mrhieu.github.io/ngTranslateEditor/#/)

**Oversigt**
* Samme app til alle sprog (undgå at have en selvstændig app for hver sprog, som skal vedligeholdes, holdes i sync og releases)
* Dynamisk sprogindlæsning (skift sprog kan ske i runtime/live uden refresh eller genindlæsning)
* Oversættelser er JSON filer med ID'er og oversættelser.
* JSON struktur nestes med namespaces, så det nemmere at holde styr på hvilken oversættelse tilhøre hvilket modul/view
* Kan bruges i JS contekst (som service i controller), som til f.eks dynamisk generede variabler og popups. Hvis scope skal opdateres i runtime, skal det wrappes i change event.
* Kan bruges i HTML på mange forskellige måder (filter, directive som content, attributes, interpolation scope, med variabler, sammen med tekst mm.)

**Tips**

- Da oversættelserne fungerer med JSON filer og ID'er, vil det være nemt at udvide med nye sprog og ændre i eksisterende tekster.

**Vær opmærksom på følgende**

- Default og fallback sprog er sat til dansk. Hvis en institution har ID 10120, 10126, 100127 vil sprog sættes til norsk (se app module under 'run'). Her kan ændres institutionID for at checke andet sprog.
- Nye ID'er som tilføjes/ændres, skal manuelt tiløjes/ændres i alle JSON filerne
- JSON ID'erne skal opdeles, så global er øverst, og herefter komponenterne i alfabetisk rækkefølge, med subkomponenter nestet (se en json language fil for eksempel).
- Pluralization skal vi designe os ud af eller om nødvendigt lave oversættelser for flertal/ental og bruge ng-if.
- Moment kan også skrifte sprog, og er sat til at følge translate logikken. Derfor skal vi bruge moment til alle datoer og tider. Hvis der bruges tid som scope samme sted man skifter sprog, skal translate change evented udløse en update af tids scopes. IBG Skærm bruger mange hardcoded dato og tids-navne, så her skal de udskiftes til at bruge moment.

**Eksempler for HTML anvendelse**

```html
<button
  ng-show="lang === 'da'"
  ng-click="changeLanguage('no')"
  translate="TRANSLATION_ID"
></button>
<button
  ng-show="lang === 'no'"
  ng-click="changeLanguage('da')"
  translate="TRANSLATION_ID"
></button>

<!-- Best solution for simple translations, with no watch overhead -->
<ANY translate="TRANSLATION_ID"></ANY>
<ANY translate>TRANSLATION_ID</ANY>

<!-- It is possible to use scope variables, but should be avoided because of watch overhead -->
<ANY translate>{{languageToBeInterpolated}} test</ANY>
<ANY translate="{{languageToBeInterpolated}}"></ANY>

<!-- As attribute -->
<input placeholder="{{'TRANSLATION_ID' | translate }}" />

<!-- As directive attribute -->
<ANY uib-tooltip-html="'{{
  'ourhome.notifications.notification_profile_info'
  | translate
}}'">
</ANY>

<ANY uib-tooltip-html="'{{
  'planner.amount_overdue_tasks'
  | translate:{amount:entity.overDueTasks.length} 
}}'">
</ANY>

<!-- It is possible to insert translations to Ionic components -->
-->
<ion-refresher
  pulling-text="{{'TRANSLATION_ID' | translate }}"
  on-refresh="refreshProfileEntry()"
>

<!-- To fix some styling targeting, it is useful to use the filter -->
<ANY class="logout-btn rounded">
    <i class="fas fa-sign-out-alt"></i>
    {{'TRANSLATION_ID' | translate}}
</ANY>

<!-- Variable replacement -->
<ANY translate="TRANSLATION_ID"
     translate-values='{ username: "PascalPrect"}'>
</ANY>

<ANY translate="TRANSLATION_ID"
     translate-values="{ username: someScopeObject.username }">
</ANY>

<ANY translate="TRANSLATION_ID"
     translate-values="{{ someScopeObject }}">
</ANY>

<!-- IMPORTANT the value name can't be camelCase. So translate-value-titleName would not work. -->
<ANY translate="TRANSLATION_ID"
     translate-value-title="{{ someScopeObject.title | translate }}">
</ANY>
```

**Eksempler for JS**

Eksempel for normal oversættelse:

```javascript
$translate('TRANSLATION_ID').then(function(translation) {
  Flash.create(
    'success',
    '<div class="flash-icon img-circle"><i class="ibg ibg-confirm"></i></div> ' +
      translation
  );
});

// view translated from js
Flash.create('error', '<ANY translate="TRANSLATION_ID"></ANY>');

// using async/await
const translation = await $translate('TRANSLATION_ID');
```

Example of using variable translation key from within translation file:
```json
"category_in_use_by": "Kategorien er i brug af {{ repeatItemsCount }} <span class=\"lowercase\">{{ typePlural | translate }}</span>."
```

Eksempel for popup med flere oversættelser:

```javascript
$translate(['TRANSLATION_ID1',
  'TRANSLATION_ID2',
  'TRANSLATION_ID3'
]).then(function(translation) {
   var tTitle = translation['TRANSLATION_ID1'];
   var tCancel = translation['TRANSLATION_ID2'];
   var tOk = translation['TRANSLATION_ID3'];
   var confirmPopup = $ionicPopup.confirm({
     title: tTitle + ' <br> "' + $scope.item.title + '"?',
     subTitle: $scope.item.dateFullFormat,
     cssClass: 'popup-confirm',
     templateUrl: 'shared/templates/modalconfirm.html',
     cancelText: tCancel,
     okText: tOk,
     scope: $scope
   });

// using async/await
const translation = await $translate(['TRANSLATION_ID1', 'TRANSLATION_ID2']);
$confirm(
 {
   ok: translation['TRANSLATION_ID1'],
     cancel: translation['TRANSLATION_ID2'],
     editItem: editItem
   },
   {
     templateUrl: require('@/shared/templates/confirm-delete-category.html'),
    size: 'custom'
   }
)
```

## Installation og opsætning af Angular-Translate

```node
npm i --save angular-translate
```

- Da vores AngularJS projekter bruger gulp, skal filerne fra node_modules manuelt kopieres til projektet.
- Kopier `angular-translate.min.js` til lib/init folderen og `angular-translate-loader-static-files.min.js` til lib/features.
- Indsæt `pascalprecht.translate` i app.module.ts modules.

Insæt følgende i app.module.ts i angular.module('ibg').config:

```javascript
// **Angular-translate
// TODO Try use determinePrefferedLanguage to set language from config init. When login, make sure InstitutionID still defines to language.
$translateProvider
  .useStaticFilesLoader({
    prefix: 'assets/i18n/',
    suffix: '.json'
  })
  // remove the warning from console log by putting the sanitize strategy
  .useSanitizeValueStrategy('sanitizeParameters')
  .fallbackLanguage('da')
  .preferredLanguage('da');
// .registerAvailableLanguageKeys(['da', 'no'], {
//   'da_*': 'da',
//   'no_*': 'no'
// })
// .uniformLanguageTag('bcp47') // enable BCP-47, must be before determinePreferredLanguage!
// .determinePreferredLanguage();
// **Angular-translate
```

Indsæt følgende i app.module.ts i angular.module('ibg').run:

```javascript
// **Angular-translate
// Set language based on institutionID
// TODO: Use the automatic?
var institutionId = authentication.getStorage('institution');
$log.debug('app.module run: institutionId:', institutionId);
var key = 'da';
if (
  institutionId == 10120 ||
  institutionId == 10126 ||
  institutionId == 10127
) {
  key = 'no';
}
$rootScope.lang = key;
$translate.use(key);
// Update momentjs locale (if language is changed and time scope needs to be live updated, then translate event needs to be listened for)
moment.locale(key);
$log.debug('app.module run: $rootScope.lang:', $rootScope.lang);
// **Angular-translate
```

Indsæt følgende i mainController.js:

```javascript
// **Angular-translate
$scope.changeLanguage = function(key) {
  $log.debug('mainController: changeLanguage: key: ', key);
  $rootScope.lang = key;
  $translate.use(key);
  // Update momentjs locale (if language is changed and time scope needs to be live updated, then translate event needs to be listened for)
  moment.locale(key);
};
// **Angular-translate
```

Opret sprogfiler, f.eks.: assets/i18n/da.json med følgende struktur:

```json
{
  "global": {
    "languageChooser": "norsk",
    "pullToRefresh": "Træk for at opdatere...",
    "email": "Email",
    "groups": "Grupper",
    "cancel": "Fortryd",
    "signup": "Tilmeld"
  },
  "activities": {
    "item": {
      "popupSignupTitle": "Vil du tilmelde dig til"
    }
  },
  "profileentry": {
    "settings": "Indstillinger",
    "myProfile": "Min profil",
    "startscreen": "Startskærm",
    "chooseWhereToStart": "Indstil hvor du vil starte, når du åbner app'en.",
    "notifications": "Notifikationer",
    "chooseWhatNotificationsToRecieve": "Indstil hvilke notifikationer du vil modtage.",
    "policy": "Privatlivspolitik",
    "debug": "Debug",
    "logout": "Log ud",
    "notify": {
      "recieveNotifications": "Modtag notifikationer",
      "recieveNotificationsAs": "Modtag notifikationer som:",
      "push": "Push",
      "recieveNotificationsWhenIRecieve": "Modtag en notifikation når jeg bliver/får:",
      "memberOfNewGroup": "Medlem af en ny gruppe",
      "newCommentOnPost": "Ny kommentar på mine opslag",
      "onMyPosts": "på mine opslag",
      "postsInGroupImIn": "Opslag i en gruppe jeg er medlem af",
      "posibilityToReset": "Du har mulighed for at sætte dine notifikationsindstillinger tilbage til jeres standard.",
      "reset": "Nulstil til standard"
    }
  }
}
```
# Webpack Angular Translate - Automatic retrieve and build translation file using Webpack Angular Translate
**[Webpack Angular Translate](https://github.com/MichaReiser/webpack-angular-translate)**
It's seems like a good idea, but there are way too many hurdles and quirks.
* The plugin doesn't work with generics/variables, so in order to get around this, you need to trick webpack into copy/write/ignore etc. the translation file to not go into loops, caching, deleting the translation file, but even then it 
doesn't work as expected.
* Dynamic ID keys in HTML files needs to be registered in the JS file. This creates quite a lot of clunky translations that may exists in many js files.
* Translation files are written as indline dotted lines, unordered. This needs a parser if a human needs to work with it.
* Default translations needs to only be declared once, or always the same everywhere.