Some examples of how to use LESS on the command line to compile .less files to .css. For GUI compilers see [this page](https://github.com/cloudhead/less.js/wiki/GUI-compilers-that-use-LESS.js).

## Cross Platform
### lessc
The binary included in this repository, `bin/lessc` works with Node.js on *nix, OSX and Windows.

Installation and usage:

1. Install [Node.js with the Node Package Manager](http://nodejs.org/download/) if you don't have it installed yet.
2. `npm install -g less`
3. `lessc source [destination] [--version] [--compress] [--yui-compress] [--verbose] [--silent] [--no-color] [--include-path=path1:path2]`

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


