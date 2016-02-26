## 0. Prerequisites
You need to have npm account and that account must be listed as less package owner on [npm](https://www.npmjs.com/package/less). 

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
