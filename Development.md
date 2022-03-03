# Getting Started

Note: the **two main entry points are src/kc_electron and src/kc_angular**. Browser extensions can be found in src/kc_extension but are experimental.

1. Make sure you have Node, NPM, and Yarn installed. The following versions were used at the time of this writing:

- [Node.js](https://nodejs.org/ru/blog/release/v16.13.1/): 16.13.1
- NPM: 8.1.2
- [Yarn](https://classic.yarnpkg.com/lang/en/docs/install/#mac-stable): 3.1.1 (v2)

After installing Node.js and Yarn, clone the repo and run the following commands (from the repo root directory) to ensure you have the correct Yarn plugins.

2. Install node modules using the following command:

```shell
yarn set version berry
yarn plugin import typescript
yarn plugin import workspace-tools
yarn install
```

**Note:** the contents of the file `.yarnrc.yml` should be the following:

```shell
nodeLinker: node-modules

plugins:
  - path: .yarn/plugins/@yarnpkg/plugin-typescript.cjs
    spec: "@yarnpkg/plugin-typescript"
  - path: .yarn/plugins/@yarnpkg/plugin-workspace-tools.cjs
    spec: "@yarnpkg/plugin-workspace-tools"

yarnPath: .yarn/releases/yarn-3.1.1.cjs
```

However, it has been pointed out that there are issues with Yarn that cause the build to fail. The best way to get around this issue is to remove the original `.yarnrc.yml`, run the above commands, then prepend the line `nodeLinker: node-modules` **before** running `yarn install`. This is a temporary workaround.

3. Build and run the project:

```shell
yarn build
yarn start
```

4. (OPTIONAL) clean the project and delete build files:

```shell
yarn clean
```

5. (OPTIONAL) purge dependencies and clear caches:

```shell
yarn purge
```

# Using Watchers for Real-Time Development

This will allow you to refresh the application and see changes in real-time, without having to recompile Electron and Angular code (the watchers auto-compile as files are
changed/saved).

1. Follow steps 1-2 above
2. Build, run, and watch the project:

```shell
yarn watch-main-dev &
yarn watch-electron-dev &
yarn start &
```

3. **Note:** changes made to Electron require you to restart the app

You can also choose to run `yarn watch-main` and `yarn watch-electron` (without the `-dev`), but they will take longer to transpile and build, and no source map will be produced.

# Create distributable binaries for MacOS, Windows and Linux

1. Clean and reinstall dependencies, then build the project:

```shell
yarn clean 
yarn purge
yarn install
yarn build
```

2. Create the distributables:

```shell
yarn dist-all
```
