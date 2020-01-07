**THIS IS CURRENTLY A FEATURE, WHICH IS DEVELOPED IN BRANCH [feature/vue](https://github.com/egodigital/vscode-powertools/tree/feature/vue) AND THAT PAGE IS CURRENTLY UNDER CONSTRUCTION!**

Instead of creating apps with [MD Bootstrap](https://mdbootstrap.com/) and [jQuery](http://youmightnotneedjquery.com/), you can also implement them in [Vue](https://vuejs.org/) and [Vuetify](https://vuetifyjs.com/).

## Global apps

First create a global app, as described [here](Apps#global-apps).

The following files will be created:

| Name | Description |
| ---- | ----------- |
| `.egoignore` | Is used to ignore the files, which should not be saved, when you create a package of the app. |
| `app.vue` | The vue file, where you can define and setup your `<template>`, `<script>` and `<style>` tags. |
| `index.js` | The [Node.js script](https://nodejs.org/) that is used as a bridge between [Visual Studio Code](https://code.visualstudio.com/api/references/vscode-api) and the [web view](https://code.visualstudio.com/api/extension-guides/webview). |
| `LICENSE` | The license, you would like to use for your app. |
| `package.json` | The package file, with all meta data. This is also required, if you need additional [npm packages](https://www.npmjs.com/) for your app.<br />In that case the file contains a `vue` property with a `(true)` value, which indicates to use Vue instead of jQuery. |
| `README.md` | Describe your app here (with [Markdown](https://en.wikipedia.org/wiki/Markdown)). |

## Workspace apps

@TODO
