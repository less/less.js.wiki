Some examples of how to use LESS on the command line to compile .less files to .css. For GUI compilers see [this page](https://github.com/cloudhead/less.js/wiki/GUI-compilers-that-use-LESS.js).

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

## Mac

OK, not for the command line, but [LESS.app](http://incident57.com/less/) is an awesome friendly user interface for compiling .less to .css on OSX.