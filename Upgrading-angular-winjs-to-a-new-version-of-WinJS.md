1. Product. Update [`angular-winjs.js`](/winjs/angular-winjs/blob/0df6d6ddae1acb4f30ff93b1ae0010de26b1ebb3/js/angular-winjs.js) based on any API changes that occurred in WinJS. Diffing `winjs.d.ts` files is a useful technique for figuring out what changed between versions.

2. Tests. Update the [unit tests](/winjs/angular-winjs/tree/master/tests) based on any changes that were made to the product code.

3. [`package.json`](/winjs/angular-winjs/blob/master/package.json). Update the [version number of WinJS](/winjs/angular-winjs/blob/0df6d6ddae1acb4f30ff93b1ae0010de26b1ebb3/package.json#L40) in `devDependencies` in the [`package.json`](/winjs/angular-winjs/blob/master/package.json) file.

4. Documentation. Update the documentation in [`README.md`](/winjs/angular-winjs/blob/master/README.md).