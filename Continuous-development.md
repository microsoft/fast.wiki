All "packages" share common script names for consistency. Additionally, each package has a readme to clearly define its own requirements for managing and doing work.

As a mono-repository whenever package files change the symbolic links will require updating.

```bash
$ lerna bootstrap
```

To run all tests on all packages.
```bash
$ lerna run test
```

To update snapshot tests for all packages with snapshots.
```bash
$ lerna run unit-tests:update
```

To run `tslint` on all TypeScript in a single package.
```bash
$ npm run tslint
```

To run and fix all `tslint` on all TypeScript in a single package.
```bash
$ npm run tslint:fix
```

To run all unit tests across a single package.
```bash
$ npm run unit-tests
```

To run all tests on a single package.
```bash
$ npm run test
```

To update snapshot tests for a package that has snapshots test.
```bash
$ npm run unit-tests:update
```

Most packages have a *watch* command that will rebuild the package's distribution when a file changes. This process can be useful when doing development across multiple packages.
```bash
npm run watch
```