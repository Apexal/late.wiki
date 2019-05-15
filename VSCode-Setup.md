# VSCode Setup


## 0. Extensions
Navigate to the **Extensions** (Ctrl+Shift+X) panel on the sidebar. Next to the names of the packages below the `package-id`s are given. Search for the extensions by name or and ensure its the right package ID before installing.

![VSCode screenshot](https://snag.gy/d9oOnl.jpg)

### Required Plugins:
- ESLint `dbaeumer.vscode-eslint`
- Vetur `octref.vetur`

### Recommended Plugns
- Bracket Pair Colorizer `coenraads.bracket-pair-colorizer`
- GitLens `eamodio.gitlens`

***

## 1. Workspace Settings
In `settings.json` (Ctrl + ,) make sure the following properties are set as such in **Workspace Settings**:
```json
	...
    "editor.tabSize": 2,
    "eslint.autoFixOnSave": true,
    "eslint.validate": [
    {
        "language": "vue",
        "autoFix": true
    },
    {
        "language": "html",
        "autoFix": true
    },
    {
        "language": "javascript",
        "autoFix": true
    }
    ],
    "vetur.format.defaultFormatter.js": "vscode-typescript",
    "vetur.format.defaultFormatter.html": "js-beautify-html"
	...
```