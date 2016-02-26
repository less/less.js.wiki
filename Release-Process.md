## 0. Prerequisites
You need to have npm account and that account must be listed as less package owner on [npm](https://www.npmjs.com/package/less). Package ownership is managed via [npm owner](https://docs.npmjs.com/cli/owner) command.

* New npm account can be created either on web page or via `npm adduser` command [manual](https://docs.npmjs.com/cli/adduser).
* Log into npm account using either `npm adduser` or `npm login` command.
* List all current owners of less.js: `npm owner ls less`.

## 1. Create Clean Master Version
Clone less.js and run unit tests:
* `git clone https://github.com/less/less.js.git`
* `cd less.js`
* `npm install`
* `grunt test`

All tests should pass on green. 

## 2. Update Version and Changelog
* Collect all changes into [`CHANGELOG.md`](https://github.com/less/less.js/blob/master/CHANGELOG.md) file. GitHub has [compare tool](https://github.com/less/less.js/compare/v2.5.3...master) which makes it easier.
* Update version number in [`lib/less/index.js`](https://github.com/less/less.js/blob/4bd587818c094acfcbfa9c462e3464266f2430b8/lib/less/index.js).
* Update version number in [`package.json`](https://github.com/less/less.js/blob/4bd587818c094acfcbfa9c462e3464266f2430b8/package.json).

Example can be [found here](https://github.com/less/less.js/commit/33fa72767e7474f3aedbbff83d8343217c08f58a).

## 3. Rebuild, Test and Commit
* Rebuild `grunt dist`.
* Test `grunt test`.
* Commit `git commit -a`.
* Tag `git tag v<version-number>`. Type `git tag` to see format of previous tags.
* Push changes to GitHub `git push --tags`.

## 4. Npm Publish
* `npm publish`

[Less.js on npm](https://www.npmjs.com/package/less) should now show correct version.

## 5. Update Documentation
Update or clone [documentation repo](https://github.com/less/less-docs/):
* Clone documentation `git clone https://github.com/less/less-docs.git`.
* Install dependencies `npm install`.

Update version number, rebuild and release
* Update version number inside [`data\less.json`](https://github.com/less/less-docs/blob/5e40fbc5c8dff7c1a65743629ff4154f98191377/data/less.json) file.
* Rebuild `grunt`.
* Commit changes `git commit -a`.
* Push changes `git push`.

TODO: then what? https://github.com/less/less-docs/issues/394#issuecomment-181076137

## 6. Update Less-preview
Link to [Less-preview repo](https://github.com/less/less-preview).

TODO: how to do it? 
