> Some examples of how to use LESS on the command line to compile .less files to .css. For GUI compilers see [this page](https://github.com/cloudhead/less.js/wiki/GUI-compilers-that-use-LESS.js).

#### Cross platform
**lessc**
> The binary included in this repository, `bin/lessc` works with Node.js on *nix, OSX and Windows.

**Usage pattern**
``` bash
lessc [option option=parameter ...] <source> [destination]
```
**Options**:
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
