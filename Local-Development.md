## Which Folder?

This repository holds code for both the front-end application (a2a) and the admin management tool (admin).  Before developing, make sure to switch your terminal directory to one of these (example: `cd a2a`).

## Dependencies

This project requires installed [NodeJS](https://nodejs.org/en/) >= v10, as well as [Yarn](https://yarnpkg.com/getting-started/install).  If you are using NVM, there is a .nvmrc file in either folder.

## Project Setup

Before developing, make sure to pull any existing remote changes with `git pull`.

```
yarn install
```

### Compiles and hot-reloads for development

```
yarn run serve
```

Open the URL provided by the serve command, typically something starting with `http://localhost:`

## Vuetify

This project uses Vuetify for UI components, layouts, etc.

[https://vuetifyjs.com/](https://vuetifyjs.com/).

There is a lot to this documentation, but the Styles & Animations and UI Components sections probably have most of what you need to get started. You can mostly drop in their examples and start going from there.

## Testing PWA

In order to test PWA, you need to build and run the application locally, outside of the serve command.  If you install the global package `serve` with yarn (`yarn global add serve`), you can use the command `yarn testpwa` to build and serve the dist directory.  Visiting the URL should prompt you to install the application.  Based on your environment, you will need to look up how to best maintain a dev environment, clearing all app data and uninstalling when necessary.


## Additional Local Commands

### Compiles and minifies for production

```
yarn run build
```

### Runs tests

```
yarn run test
```

### Lints and fixes files

```
yarn run lint
```

### Customize configuration

See [Configuration Reference](https://cli.vuejs.org/config/).