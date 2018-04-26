## Unknown errors
For issues that are not clear, start from a clean slate by running the following commands in order. This will delete all `package-lock.js` files and `node_modules` in all packages and then install and rebuild dependencies and symbolic links between packages.
```bash
$ lerna clean
$ node build/clean-package-locks.js
$ lerna bootstrap
```

Then retest, to determine if the issues have been resolved.
```bash
$ lerna run test
```