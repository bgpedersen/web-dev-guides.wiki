## Contents
* [Extensions](#extensions)
  * [Extentions I use](#extentions-i-use)
  * [Prettier](#prettier)

**Web guides**
* [Setup VS Code as GIT editor](https://stackoverflow.com/questions/30024353/how-to-use-visual-studio-code-as-default-editor-for-git)

## Extensions

### Extentions I use
*   Angular-BeastCode v8.1.2
*   bracket-pair-colorizer-2 v0.0.29
*   code-settings-sync v3.4.3
*   debugger-for-chrome v4.12.6
*   gitignore v0.6.0
*   gitlens v10.2.0
*   Lodash v1.0.0
*   ng-template v0.900.11
*   npm-intellisense v1.3.0
*   prettier-vscode v3.20.0
*   project-manager v10.10.0
*   typescript-hero v3.0.0
*   vscode-html-css v0.2.3
*   vscode-icons v9.7.0
*   vscode-npm-script v0.3.11
*   vscode-sort-json v1.18.0
*   vscode-typescript-tslint-plugin v1.2.3
*   vscode-yaml v0.6.1

### Prettier
Use prettier to follow a set of styling rules for auto-formatting ([article: Code style matters](https://christianlydemann.com/style-angular-apps-using-prettier-and-tslint/)). VS Code settings for prettier might sometimes not work, instead make project file in root `.prettierrc` and put options here
```json
{
  "printWidth": 120,
  "singleQuote": true
}
```

If your using TSLint and Prettier, then use [tslint-config-prettier](https://github.com/prettier/tslint-config-prettier) to make TSLint only do TS errors/warnings and Prettier only do the formatting corrections. This way TSLint don't conflict with prettier formatting. 
Install `npm install --save-dev tslint-config-prettier` and make your tslint.json:
```json
{
  "extends": ["tslint:latest", "tslint-config-prettier"]
}

```