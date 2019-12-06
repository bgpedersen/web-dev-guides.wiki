**All official guides says to use Karma with Jasmine. Because technology evolves, this is no longer a good option for testing an up to date AngularJS application using Webpack.**

# TL;DR
Use [Mocha Pack](https://github.com/sysgears/mochapack), which is an updated version of [Mocha Webpack](https://github.com/zinserjan/mocha-webpack) together with assert library [UnexpectedJS](http://unexpected.js.org/) and Sinon for mocking and also unexpected-sinon to expand unexpected with function calls test.

# Why [Mocha Pack](https://github.com/sysgears/mochapack) ?
* Runs in NodeJS with pure javascript (no browser)
* Doesn't have to inject Angular og JQuery, so you can mock everything as you expect them to be and behave, so nothing runs out of your control
* Runs very well together with Webpack, meaning
  * Uses dependency graph, so when running in watch mode, only run tests that are in the dependency of the code being changed
  * Uses source maps very well, to give feedback about where error happens and stack trace 
* Runs very well with assert library like [UnexpectedJS](http://unexpected.js.org/) to build on top of Mocha assert

# Why not [Karma](https://github.com/karma-runner/karma)?
* Karma runs in a browser (psst headless option is still a invisible browser). Because Karma runs in a browser, running tests takes a long time.
* Karma is very bad at supporting source maps, so locating the stack trace og an error is very hard.
* Karma has to inject Angular and will run functions before you can intercept them

# Why not [Jest](https://github.com/facebook/jest)?
* Jest runs its own runner (black box), where it mocks several Node commands etc. So you will not have access to all normal node functionality like import, export and others.
* Jest runs several process in parallel, meaning if there are cross dependencies between the processes, it is very hard to debug.
