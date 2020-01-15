# References
* [Migrate guide UI Router from 0.x to 1.x](https://ui-router.github.io/guide/ng1/migrate-to-1_0#state-change-events)
* [UI Router Wiki](https://github.com/angular-ui/ui-router/wiki)

_Example_
```javascript
// $transitions is injected into controller
// empty object as state, means any state
$transitions.onBefore({}, function(transition) {
    let from = transition.from().name;
    let to = transition.to().name;
})
```

