**TODO**: Combine with [[Command Line Options]]

Some examples of how to use LESS on the command line to compile .less files to .css. For GUI compilers see [this page](https://github.com/cloudhead/less.js/wiki/GUI-compilers-that-use-LESS.js).

## Cross Platform
### lessc
The binary included in this repository, `bin/lessc` works with Node.js on *nix, OSX and Windows.

Installation:

1. Install [Node.js with the Node Package Manager](http://nodejs.org/download/) if you don't have it installed yet.
2. `npm install -g less`

Usage:
```
lessc [option option=parameter ...] <source> [destination]
```
Options:
```
  -h, --help              Print help (this message) and exit.
  --include-path          Set include paths. Separated by `:'. Use `;' on Windows.
  --no-color              Disable colorized output.
  -s, --silent            Suppress output of error messages.
  --strict-imports        Force evaluation of imports.
  --verbose               Be verbose.
  -v, --version           Print version number and exit.
  -x, --compress          Compress output by removing some whitespaces.
  --yui-compress          Compress output using ycssmin
  -O0, -O1, -O2           Set the parser's optimization level. The lower
                          the number, the less nodes it will create in the
                          tree. This could matter for debugging, or if you
                          want to access the individual nodes in the tree.
  --line-numbers=TYPE     Outputs filename and line numbers.
                          TYPE can be either 'comments', which will output
                          the debug info within comments, 'mediaquery'
                          that will output the information within a fake
                          media query which is compatible with the SASS
                          format, and 'all' which will do both.
  -rp, --rootpath         Set rootpath for url rewriting in relative imports and urls.
                          Works with or withour the relative-urls option.
  -ru, --relative-urls    re-write relative urls to the base less file.
```

### Wro4j Runner CLI
Download the [wro4j-runner.jar](http://wro4j.googlecode.com/files/wro4j-runner-1.4.1-jar-with-dependencies.jar) file and run the following command: 

`java -jar wro4j-runner-1.5.0-jar-with-dependencies.jar --preProcessors lessCss`

More details can be found here: [Wro4j Runner CLI](http://code.google.com/p/wro4j/wiki/wro4jRunner)

### recess
Twitter's code quality tool for CSS built on top of LESS

https://github.com/twitter/recess

### CSS::LESSp

http://search.cpan.org/~drinchev/CSS-LESSp/

`lessp.pl css.less > css.css`

### autoless
A .less files watcher, with dependency tracking (changes to imported files cause other files to be updated too) and growl notifications.

https://github.com/jgonera/autoless

## Windows
### with Windows Script Host

[LESS.js for Windows](https://github.com/duncansmart/less.js-windows) with this usage: 

`cscript //nologo lessc.wsf input.less [output.css] [-compress]` 

or 

`lessc input.less [output.css] [-compress]`

### dotless
[dotless for Windows](http://www.dotlesscss.org/) can be run like this:

`dotless.Compiler.exe [-switches] <inputfile> [outputfile]`


