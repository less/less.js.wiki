> Compile LESS to CSS using the command line or GUI tools

### Command Line

Using the command line, you must first install [Node.js with the Node Package Manager](http://nodejs.org/download/):

``` bash
npm install -g less
```
And then:
``` bash
lessc styles.less styles.css
```

#### Node.js compilers
* **[assemble-styles](https://github.com/assemble/assemble-styles)**: Full-featured Grunt.js plugin for compiling LESS files to CSS, with additional options for maintaining libraries of LESS components and themes. For advanced users, this plugin allows you to define and manage LESS "packages" or "bundles" using JSON, [Lo-dash](https://github.com/bestiejs/lodash)(underscore) templates (e.g. `<%= bootstrap.less %>`), and [node-glob](https://github.com/isaacs/node-glob) / [minimatch](https://github.com/isaacs/minimatch) (e.g. `'../src/**/*.less"`).
* **[RECESS](https://github.com/twitter/recess)**: Twitter's code quality tool for CSS built on top of LESS.
* **[autoless](https://github.com/jgonera/autoless)**: A LESS files watcher, with dependency tracking (changes to imported files cause other files to be updated too) and growl notifications.


### GUI 
TODO: move over a summary of GUI tools