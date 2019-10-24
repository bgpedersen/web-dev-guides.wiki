# Angular + Ionic 4

## Overordnet forklaring

  - Indsætte i18n attributes med custom IDs og beskrivelser på alle HTML elementer som skal oversættes
  - Bruger Angulars' i18n indbyggede library til at generere en master .xlf (XLIFF) på baggrund af i18n attibutes på html elementerne ([[https://angular.io/guide/i18n#create-a-translation-source-file-with-ng-xi18n|https://angular.io/guide/i18n#create-a-translation-source-file-with-ng-xi18n]])
  - Bruger xliffmerge, som med xliffmerge scriptet auto-generere/merge .xlf-filer for hver language ([[https://github.com/martinroob/ngx-i18nsupport/wiki/Tutorial-for-using-xliffmerge-with-angular-cli|https://github.com/martinroob/ngx-i18nsupport/wiki/Tutorial-for-using-xliffmerge-with-angular-cli]]). Mulige options [[https://github.com/martinroob/ngx-i18nsupport/tree/master/projects/xliffmerge|https://github.com/martinroob/ngx-i18nsupport/tree/master/projects/xliffmerge]]
  - Hver .xlf language fil kan nu oversættes med et program af en person
  - Herefter skal hver fil konverteres til JSON med et custom script.
  - Bruger ngx-translate library med JSON-filer i runtime til at indsætte oversættelserne, de steder hvor man har indsat et language attribute fra librariet ([[https://github.com/ngx-translate/core|https://github.com/ngx-translate/core]])
  - 'Outside Templates' oversættelser, sker med vores egen 'custom-translations.json' fil, som bliver hentet ind med en service i en funktion som tager en 'key'.

## Teknisk fremgang HTML normal

  * Indsæt i18n attribute på html elementer med syntax: "**tekstpåengelsk** @@**modul**#**page**#**name**". Det som kommer efter @@ er ID.
  * Indsæt translate attribute med **translate**
  * Indsæt **modul** #**page** #**name** som indhold


`<ion-label i18n="Latest entities@@home#home#latestEntities"`
  `translate="home#home#latestEntities">`
`</ion-label>`

`​​​​​​<ion-label position="stacked"`
  `text-wrap`
  `i18n="Enter your email here to recieve an activation link@@login#forgotPassword#enterEmailText"`
  `translate="login#forgotPassword#enterEmailText">`
`</ion-label>`


==== Teknisk fremgang HTML attributes (placeholder, text etc.) ====

  * Indsæt i18n-**//attribute //**  på html element med syntax: "//**tekstpåengelsk**//  @@//**modul**//  #//**page**//  #//**name**//  ". Det som kommer efter @@ er ID.
  * Indsæt translate attribute [attr.//**attribute**//  ]="'//**modul**//  #//**page**//  #//**name**//  ' | translate"
  * Indsæt **//attribute//**  ="//**modul**//  #//**page**//  #//**name**//  "
<code>
<ion-back-button i18n-text="Back@@global#back"
  [attr.text]="'global#back' | translate"
  text="global#back"
  defaultHref="login/login">
</ion-back-button>
</code>

Som man kan se på eksemplet ovenfor, bruger jeg syntaxen global#**name **for ofte brugte oversættelser.

==== Teknisk fremgang COMPONENTS (modals, etc. genereret uden for HTML) ====

  * Outside Template-oversættelser, sker med vores egen 'custom-translations.json' fil. Den hentes af languageService med funktionen translateCustom som tager en '**key**'. Funktionen aflæser selv det nuværende valgte sprog. Man kan åbne src/i18n/custom-translations for at se og tilføje oversættelser. Eksempel:

<code level1>
const trans_chooseResident = await this.languageService.translateCustom('chooseResident');
</code>

==== Extract i18n og generer XLF-filer ====

Kør package.json script m. xliffmerge som genererer og merger alle sprogfilerne til xlf i src/i18n directory:

<code>
npm run createxlf
</code>

Filerne kan nu oversættes manuelt eller med et program såsom Poedit [[https://poedit.net/|https://poedit.net/]]

==== Generer JSON language filer som app bruger i runtime til at indsætte oversættelserne ====

For at oversætte i runtime, bruger vi ngx-translate til at indhente json oversættelserne. Derfor skal vi generere JSON fra XLF. Kør command for hver sprog (kører package.json script som kører custom script som trækker xml data'en ud, og laver en json fil med den opbygning som ngx-translate bruger:

<code>
npm run xlftojson da
</code>

**OBS: GIT global settings for Line Endings skal indstilles således at Windows checkout'er med LF line endings. Ellers tror Xliffmerge at oversættelsesfilerne er forskellige hvis Windows converterer LF til CRLF ved checkout.:**

Se nuværende settings:

<code>
git config --global --edit

git config --global core.autocrlf input
</code>

Opsætning af TranslateModule er indsat i CoreModule. Der er desuden lavet en languageService til at håndtere languages og et shared component som kan indsættes til at vælge sprog med.
