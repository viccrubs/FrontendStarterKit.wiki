New Console Interface (CLI) Commands are introduced for conveniences.

# Overview

| Command | Description |
| --- | --- |
| `npm run test` | Run [unit tests](https://github.com/viccrubs/FrontendStarterKit/wiki/Unit-tests). |
| `npm start` | Start webpack-dev-server at http://localhost:3000. HMR (Hot Module Replacement) is enabled so that you may see the changes live while editing source code. |
| `npm run cleandist` | See below. |
| `npm run build` | Clean dist then build project with production mode. Built files will be put in `dist` directory. |
| `npm run serveProd` | Execute `deploy/serveProd.js` to serve built files using `express`. You may build project before executing this command. |
| `npm run lint` | Run TSLint to find code format errors and try to fix them. | 

## `npm cleandist`

This will execute `deploy/cleandist.js` to **clean the distribution folder (/dist)**. By default, directory `.git` and file `CNAME` will preserved so that for publishing sites into `GitHub Pages`, CNAME and git configurations can be saved.

You may configure the directories and files that would be preserved by modifying these arrays in `dist/cleandist.js`:

```js
const preservedDirectories = [".git"];
const preservedFiles = ["CNAME"];
```