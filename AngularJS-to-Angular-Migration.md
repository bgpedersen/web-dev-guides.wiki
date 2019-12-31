# AngularJS to Angular Migration

**Google docs link**
* https://docs.google.com/document/d/1uNbpNwi1p6-t33hwr9I46FIoHQXw7530Cq4dhI1PXOs/edit#heading=h.968jdikk870l

## AngularJS til Angular

### Links
**YouTube**
* 2019 - Matt Weimer - AngularJS to Angular 7 Migration https://youtu.be/b9fzQjsAbmw
* Migrating from AngularJS to Angular | Elana Olson | AngularConnect 2018 https://youtu.be/fFLKEtIqZeY

**Guides**
* Official upgrade guide https://angular.io/guide/upgrade
* Official ngUpgrade Wiki og Community  https://github.com/angular/ngMigration-Forum/wiki/ngUpgrade
* Mindre migration guide 2019 (https://gofore.com/de/migration-from-angularjs-part3/)
* AngularJS Style Guide https://github.com/toddmotto/angularjs-styleguide 

**Tools**
* ngMigration Assistent (scanner og giver statistik og analyse for hvordan man bedst migrerer den specifikke app og hvilke forberedelser som er nødvendige før migration) https://github.com/ellamaolson/ngMigration-Assistant
* TypeWiz (TypeWiz to help convert your JavaScript code to Typescript by automatically including types where needed.) https://github.com/urish/typewiz
* ng-lift (The ng-lift CLI allows automatic template upgrade) https://github.com/urish/ng-lift

**Eksempler**
* https://github.com/vizjerai/angularjs-to-angular (2018)
* https://github.com/thomsonreuters/FEF/tree/master/ng-rosetta (2017)
* https://github.com/mattwilson1024/angular-hybrid (2017)
* https://github.com/angular-upgrade-examples/todo-app/ (2017, via commits)

### Migration
**Migration path: Incremental Migration**

Incremental Migration: Hybrid app, begge frameworks på samme tid. ngUpgrade module til dette. Består af 4 faser (forberedelse, bootstrapping, migration, cleanup)


**Fase 0: Forberedelse**
* AngularJS 1.5 components. Fra AngularJS 1.5 kan man bruge ‘component directives’ som gør det nemmere at migrerer, hvis man omskriver sine gamle controllers til dette. Kan også bruges som upgraded, så de kan bruges i  Angular context uden migration hvis man vil.
* Brug Webpack og lav alle components/controllers med imports
* Fjern $scope og $rootScope (omskriv $rootScope til services).
* Brug ES6 og TS classes
* Brug TypeScript i migreringen til nye filer (ikke til gamle filer)
* Brug Angular CLI, flytte gamle build tools ind i det det nye Angular CLI som bruger integreret Webpack som kan bruge Angular Builders.
* Brug “Folder By Module”, delte componenter i Shared/Common Module
* Router: Brug @uirouter/angular-hybrid ( https://github.com/ui-router/angular-hybrid ). Angulars nye Router, kan kun bruges hvis alt er Angular Components. Derfor skal vi bruge Angular-UI hybrid router som kan serve både AngularJS og Angular indtil det hele er migreret.


**Fase 1: Bootstrapping**

* Lav ny Angular sample app med Cli og flyt filer (se video) til AngularJS app. Installer packages fra package.json fra sample app + nogle ekstra for hybriden. Fjern gamle AngularJS packages og gamle npm scripts.
* Ændre angular.json, projekt navn, applikation prefix, SCSS style, global styles, global scripts.
* Kopier fra sample src/styles.scss med global styles. Kopier og ændre src/tslint.json med din app prefix til nye components creation.
* src/app/App.module.ts import ngUpgrade og ui router hybrid version. Tilføj lidt bootstrap ajs code. See video/guides.
* Kopier src/main.ts og import ajs module og states. Lav AngularJS module global og kopier ui router boiler code.
* Lav app.module.ajs.ts og lav boiler code. Rename alle ajs modules.
* Fjern ng-app i index.html så den ikke bootstrap to gange.
* Setup src/typings.d.ts globale variabler til Angular og node.
* Angular Builders til at udvide Angular.json for eksempel ng-annotate loader.
* Efter kopiering og hybrid bootstrap, ng serve for at startup koden.


**Fase 2: Migration**

Før migration lav strategi for hvad man migrerer først. Det anbefales at brug ‘Bottom-up’ strategi, dvs. omskrive angularjs sub components til angular, fordi det nemmere at downgrade fra Angular 7 til AngularJS og bruge dem i gamle angularjs kode. Hvis man bruger ‘Top Up’, altså opgradere angularjs til at kunne bruges i angular, skal man omskrive til component directives og bruge upgrade. Per Feature modules er bedst at migrerer. Interceptors kan ikke migreres. Begge versioner skal kører parallelt.

* Lav alt kode til single funktion/es6/ts classes så de kan importes. Brug evt. component decorator. Inject med constructors. Lav bindings. Lav life cycles. Migrer template syntax fra ajs til Angular. Se Angular.io/guide/cheatsheet. Man kan bruge tool ng-lift til at gøre dette automatisk.
* Opdater module med det nye components. Husk downgraded components er en “entry” i app module.
* Opdater ui route state.
* Opgrader evt. ajs services og controllers så de kan bruges i Angular 7 koden.

--

For at bruge et downgraded component, skal man bruge kebab case i brackets i angularjs HTML. For services skal man også injecte med en speciel syntax, så angular services kan bruges i angularjs.
Attributes directives og http interceptors kan ikke upgrades, de skal migreres.
Unit tests kan ikke bruge begge frameworks, så unit tests skal bare sættes op med standard Angular 7 test og mock alle dependencies.


**Fase 3: Cleanup**

Efter migration (som vil være en process i mange måneder)
* Clean AngularJS filer, moduler, directives, filters, http interceptors. Fjern wrapper osv for downgrading.
* Uninstall package.json dependencies of ngUpgrade og ui router hybrid. Install uirouter/angular.
* Lav app root component til entry point og tilføj ui view. Fjern alt fra Fase 1. Opdater app module.ts. Clean main.ts. opdater src/test.ts og typings.d.ts.
