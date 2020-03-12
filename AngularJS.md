## Contents
* [i18n (internationalization)](#i18n-internationalization)
  * [Angular Translate](#angular-translate)
  * [Webpack Angular Translate](#webpack-angular-translate)
* [Testing](#testing)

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
**References**
* [Webpack Angular Translate](https://github.com/MichaReiser/webpack-angular-translate)

Automatic retrieve and build translation file using Webpack Angular Translate

It's seems like a good idea, but there are way too many hurdles and quirks.
* The plugin doesn't work with generics/variables, so in order to get around this, you need to trick webpack into copy/write/ignore etc. the translation file to not go into loops, caching, deleting the translation file, but even then it 
doesn't work as expected.
* Dynamic ID keys in HTML files needs to be registered in the JS file. This creates quite a lot of clunky translations that may exists in many js files.
* Translation files are written as indline dotted lines, unordered. This needs a parser if a human needs to work with it.
* Default translations needs to only be declared once, or always the same everywhere.

## Testing
**All official guides says to use Karma with Jasmine. Because technology evolves, this is no longer a good option for testing an up to date AngularJS application using Webpack.**

**TL;DR**

Use [Mocha Pack](https://github.com/sysgears/mochapack), which is an updated version of [Mocha Webpack](https://github.com/zinserjan/mocha-webpack) together with assert library [UnexpectedJS](http://unexpected.js.org/) and [Sinon](https://sinonjs.org/releases/latest/mocks/) for mocking and [unexpected-sinon](https://github.com/unexpectedjs/unexpected-sinon) for extending unexpected asserts
* [UnexpectedJS assertions](http://unexpected.js.org/assertions/any/to-be/)
* [UnexpectedJS Sinon assertions](https://unexpected.js.org/unexpected-sinon/assertions/spy/was-called/)

**Why [Mocha Pack](https://github.com/sysgears/mochapack) ?**

* Runs in NodeJS with pure javascript (no browser)
* Doesn't have to inject Angular og JQuery, so you can mock everything as you expect them to be and behave, so nothing runs out of your control
* Runs very well together with Webpack, meaning
  * Uses dependency graph, so when running in watch mode, only run tests that are in the dependency of the code being changed
  * Uses source maps very well, to give feedback about where error happens and stack trace 
* Runs very well with assert library [UnexpectedJS](http://unexpected.js.org/) to build on top of Mocha assert
* Runs very well with extending UnexpectedJS asserts with [Unexpected-Sinon](https://github.com/unexpectedjs/unexpected-sinon)
* Runs very well with [Sinon](https://sinonjs.org/releases/latest/mocks/) for mock

Tip: To test variables inside promises that you dont know when is finished, create this global function, import it
```javascript
export function flushPromises() {
  return new Promise(resolve => setImmediate(resolve));
}
```
..and call it  before the expects that tests for variables inside a promise:
`await flushPromises();`
This will run on next NodeJS tick, when all promises are done.

**Why not [Karma](https://github.com/karma-runner/karma) ?**

* Karma runs in a browser (psst headless option is still a invisible browser). Because Karma runs in a browser, running tests takes a long time.
* Karma is very bad at supporting source maps, so locating the stack trace og an error is very hard.
* Karma has to inject Angular and will run functions before you can intercept them

**Why not [Jest](https://github.com/facebook/jest) ?**

* Jest runs its own runner (black box), where it mocks several Node commands etc. So you will not have access to all normal node functionality like import, export and others.
* Jest runs several process in parallel, meaning if there are cross dependencies between the processes, it is very hard to debug.

**Example of AngularJS test file**

```typescript
import 'mocha';

import { flushPromises } from '@test/helpers';
import Sinon = require('sinon');

import bookableItemController from './bookableItemController';

interface AnyScope {
  [k: string]: any;
}

let expect = require('unexpected').clone();
expect.use(require('unexpected-sinon'));

describe('Bookable item controller', function() {
  let institutionId;
  let bookableItemService;
  let $scope: AnyScope;
  let $rootScope;
  let Flash;
  let $q;
  let authentication;
  let uploadService;
  let $confirm;
  let $stateParams;
  let LB;
  let itemService;
  let $state;
  let $exceptionHandler;
  let notificationItemService;

  beforeEach(async function() {
    institutionId = 1;
    bookableItemService = {
      getBookableTypeItem: Sinon.stub()
    };

    $scope = {
      user: {
        isSuperuser: false
      },
      $parent: { institution: { id: 1 } },
      setFocus: Sinon.stub(),
      $on: Sinon.stub()
    };
    $rootScope = {
      $on: Sinon.stub(),
      $broadcast: Sinon.stub()
    };

    Flash = {};
    $q = {};
    authentication = {
      getCookie: Sinon.stub()
        .withArgs('institution')
        .returns(institutionId)
    };

    uploadService = {};
    $confirm = Sinon.stub().resolves();
    $stateParams = {};
    LB = {
      getDepartments: Sinon.stub().resolves([{ id: 1 }]),
      getResidents: Sinon.stub().resolves([{ id: 1 }]),
      getEmployees: Sinon.stub().resolves([{ id: 1 }]),
      fetchAllItems: Sinon.stub().resolves([{ id: 1 }]),
      getExternalDepartments: Sinon.stub().resolves([{ id: 1 }]),
      getBookableCountFutureBookings: Sinon.stub().resolves({ count: 5 }),
      deleteItem: Sinon.stub().resolves({})
    };
    itemService = {};
    $state = {
      go: Sinon.stub()
    };
    $exceptionHandler = {};
    notificationItemService = {
      getReminders: Sinon.stub(),
      getRemindersEnd: Sinon.stub()
    };
  });

  describe('Controller checks', function() {
    it('Should not call state.go when has institution id', async function() {
      bookableItemController(
        $scope,
        $rootScope,
        bookableItemService,
        Flash,
        $q,
        authentication,
        uploadService,
        $confirm,
        $stateParams,
        LB,
        itemService,
        $state,
        $exceptionHandler,
        notificationItemService
      );
      await flushPromises();
      expect($state.go, 'was not called');
      expect($scope.departments, 'to satisfy', [{ id: 1 }]);
    });
    it('Should go to main.booking.bookable when no institution id', async function() {
      $scope.$parent.institution = {};
      bookableItemController(
        $scope,
        $rootScope,
        bookableItemService,
        Flash,
        $q,
        authentication,
        uploadService,
        $confirm,
        $stateParams,
        LB,
        itemService,
        $state,
        $exceptionHandler,
        notificationItemService
      );
      await flushPromises();
      expect($state.go, 'to have a call satisfying', ['main.booking.bookable']);
    });
  });

  describe('Controller actions', function() {
    beforeEach(async function() {
      bookableItemController(
        $scope,
        $rootScope,
        bookableItemService,
        Flash,
        $q,
        authentication,
        uploadService,
        $confirm,
        $stateParams,
        LB,
        itemService,
        $state,
        $exceptionHandler,
        notificationItemService
      );
      await flushPromises();
    });
    describe('Deleting a Bookable', function() {
      it('Should delete a Bookable when confirmed', async function() {
        $scope.user.isSuperuser = true;
        $scope.editItem = {
          id: 1,
          title: 'test',
          user: $scope.user.isSuperuser
        };
        $scope.delete();
        await flushPromises();
        expect(LB.getBookableCountFutureBookings, 'to have a call satisfying', {
          args: [1]
        });
        expect($confirm, 'to have a call satisfying', {
          args: [
            expect
              .it('to be an object')
              .and('to satisfy', { item: { inUseByCount: 5 } }),
            expect.it('to be an object')
          ]
        });
        expect(LB.deleteItem, 'to have a call satisfying', {
          args: ['Bookables', { id: 1, institutionId: 1, status: 0 }]
        });
        expect($rootScope.$broadcast, 'to have a call satisfying', {
          args: ['item:deleted']
        });
      });
      it('Should not delete a Bookable when pressing cancel', async function() {
        $scope.user.isSuperuser = true;
        $scope.editItem = {
          id: 1,
          title: 'test',
          user: $scope.user.isSuperuser
        };
        $confirm.onCall(0).rejects();
        $scope.delete();
        await flushPromises();
        expect(LB.deleteItem, 'was not called');
      });
    });
  });
});

```