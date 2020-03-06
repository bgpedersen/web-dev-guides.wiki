# Analyze your bundle with webpack analyzer
* Install analyzer `npm install webpack-bundle-analyzer --save-dev`
* modify your package.json scripts section with `"analyze": "ng build --prod --stats-json && webpack-bundle-analyzer dist/profile-image-creator/stats-es2015.json"`
* npm run analyze

Pay attention to your project name after `dist/`

# Extending angular with webpack
* [Personalize your angular build with webpack](https://dzone.com/articles/personalize-your-angular-build-with-webpack)