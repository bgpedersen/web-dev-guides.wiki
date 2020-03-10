# Analyze your bundle with webpack analyzer 
* Install analyzer `npm install webpack-bundle-analyzer --save-dev`
* modify your package.json scripts section with `"analyze": "ng build --prod --stats-json && webpack-bundle-analyzer dist/profile-image-creator/stats-es2015.json"`
* npm run analyze

Replace `/profile-image-creator/` with your project name. 

## Reading the bundle output
**stat**

This is the "input" size of your files, before any transformations like minification.

It is called "stat size" because it's obtained from Webpack's stats object.


**parsed**

This is the "output" size of your files. If you're using a Webpack plugin such as Uglify, then this value will reflect the minified size of your code.

**gzip**

This is the size of running the parsed bundles/modules through gzip compression.

## References
* [Webpack bundle analyzer](https://www.npmjs.com/package/webpack-bundle-analyzer)

# Extending angular with webpack
* [Personalize your angular build with webpack](https://dzone.com/articles/personalize-your-angular-build-with-webpack)