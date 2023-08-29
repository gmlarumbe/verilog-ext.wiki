## `verilog-ts-mode` requirements ##
* Emacs 29: makes use of native `treesit` API
* Installation of `libtree-sitter.so` shared object
* Installation of Verilog grammar

To install `libtree-sitter.so` there are different options depending on your OS:

* Ubuntu:
``` shell
$ sudo apt-get install tree-sitter
```
* Arch:
``` shell
$ sudo pacman -S tree-sitter
```
* Manually:
```shell
$ git clone https://github.com/tree-sitter/tree-sitter.git
$ cd tree-sitter
$ make && sudo make install
```

To install the Verilog grammar simply run:
  * <kbd>M-x</kbd> `verilog-ts-install-grammar` <kbd>RET</kbd>

Once Tree-sitter has been properly configured for Emacs 29 the following commands should return `t`:
```elisp
(treesit-available-p)
(treesit-language-available-p 'verilog)
```
