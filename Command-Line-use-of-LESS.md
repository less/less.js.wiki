Some examples of how to use LESS on the command line to compile .less files to .css. For GUI compilers see [this page](https://github.com/cloudhead/less.js/wiki/GUI-compilers-that-use-LESS.js).

## Cross Platform
### Wro4j Runner CLI
Download the [wro4j-runner.jar](http://wro4j.googlecode.com/files/wro4j-runner-1.4.1-jar-with-dependencies.jar) file and run the following command: 

`java -jar wro4j-runner-1.4.1-jar-with-dependencies.jar --preProcessors lessCss`

More details can be found here: [Wro4j Runner CLI](http://code.google.com/p/wro4j/wiki/wro4jRunner)


## *nix / OSX
### lessc

The binary included in this repository, `bin/lessc` works with Node.js on *nix and OSX, and has the following usage:

`lessc source [destination] [--version] [--compress] [--verbose] [--silent] [--no-color] [--include path]`

## Windows
### with Node.js
[Less.app for Windows (Sort of)](http://www.vertstudios.com/blog/less-app-windows-sorta/) with this usage:

`node less.js` in the same directory as your .less files
(Note: you'll need [this less.js](http://www.vertstudios.com/blog/images/less-app-windows/less.js))

### with Windows Script Host

[LESS.js for Windows](https://github.com/duncansmart/less.js-windows) with this usage: 

`cscript //nologo lessc.wsf input.less [output.css] [-compress]` 

or 

`lessc input.less [output.css] [-compress]`

or

### With .Less

[.Less](http://www.dotlesscss.org)

## Mac

OK, not for the command line, but [LESS.app](http://incident57.com/less/) is an awesome friendly user interface for compiling .less to .css on OSX.