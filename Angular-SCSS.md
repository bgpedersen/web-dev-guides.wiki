# Avoid relative hell when importing your styles
Insert stylePreprocessorOptions to your angular.json under options for your build:
```
"options": {
            "outputPath": "dist/profile-image-creator",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "tsconfig.app.json",
            "aot": true,
            "assets": ["src/favicon.ico", "src/assets"],
            "styles": ["src/styles/main.scss"],
            "stylePreprocessorOptions": {
              "includePaths": ["src/styles"]
            },
            "scripts": []
          },
```
and then reference your styles/abstracts/_variables.scss like this `@import 'abstracts/variables';`

# Links
* [How to share styles between Angular Components](https://dev.to/michaeljota/how-to-share-styles-between-angular-components-nhm)