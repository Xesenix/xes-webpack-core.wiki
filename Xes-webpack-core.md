This library hides webpack configuration behind set of parameters provided via package.json apps field.

| __pakage.json param__ | __default__ | __description__
| --- | --- | --- |
| __apps.[appName].rootDir__ | src | directory (relative to project root) where all source code and other assets resides
| __apps.[appName].outDir__ | dist | directory (relative to project root) in which to put builded application
| __apps.[appName].main__ | ['main.js'] | entry points to your application (relative to `package.apps.[appName].rootDir`)
| __apps.[appName].moduleImportPaths__ | [''] | list of paths (relative to project root) on which to look for imported modules when calling `import` or `require` directives
| __apps.[appName].test__ | 'main.test.js' | entry point for tests (relative to `package.apps.[appName].rootDir`)
| __apps.[appName].assets__ | ['assets'] | all asset and resource you want to move to build assets directory (you can use glob patterns or just link to directory) (relative to `package.apps.[appName].rootDir`)
| __apps.[appName].fonts__ | ['fonts'] | all fonts resource you want to move to build fonts directory (you can use glob patterns or just link to directory)
| __apps.[appName].styles__ | ['styles/styles.scss'] | all stylesheets you want to use as entry points
| __apps.[appName].stylesImportPaths__ | ['./styles'] | list of paths (relative to `package.apps.[appName].rootDir`) on which to look when importing stylesheet via `@import`
| __apps.[appName].vendor__ | [] | all vendor scripts you want to push to vendor bundle
| __apps.[appName].template__ | index.html | html template that you want to use as template for website
| __apps.[appName].templateData__ | {} | html template is handled by ejs loader so you can put here additional data that will be passed to `htmlWebpackPlugin.options.data` you can also access _package.json_ from `htmlWebpackPlugin.options.packageConfig`
| __apps.[appName].languages__ | ['en'] | list of languages that will be used by application
| __apps.[appName].localesDir__ | 'locales' | directory for storing translations (relative to `package.apps.[appName].rootDir`)