## `verilog-ts-mode` requirements ##
* Emacs 29: makes use of native `treesit` API
* Installation of `tree-sitter`
* Installation of Verilog grammar

To install `tree-sitter` there are different options:

* Via [npm](https://www.npmjs.com/package/tree-sitter)
* Manually:
```shell
$ git clone https://github.com/tree-sitter/tree-sitter.git
$ cd tree-sitter
$ make && sudo make install
```

Installation of grammar can be automated through the script:
```shell
$ .github/scripts/install-ts-grammar.sh
```
Previous script will install `libtree-sitter-verilog.so` at `$HOME/.emacs.d/tree-sitter`.

## Usage ##
Once Tree-sitter has been properly configured for Emacs 29 the following commands should return `t`:
```elisp
(treesit-available-p)
(treesit-language-available-p 'verilog)
```

And the following snippet could be used as an example configuration to open Verilog files with `verilog-ts-mode`:
```elisp
(use-package verilog-ext
  :straight (:host github :repo "gmlarumbe/verilog-ext"
             :files ("verilog-ext.el" "verilog-ts-mode.el" "snippets"))
  :after verilog-mode
  :demand
  :hook ((verilog-mode . verilog-ext-mode))
  :mode (("\\.v\\'"   . verilog-ts-mode)
         ("\\.sv\\'"  . verilog-ts-mode)
         ("\\.vh\\'"  . verilog-ts-mode)
         ("\\.svh\\'" . verilog-ts-mode))
  :config
  (verilog-ext-mode-setup))
```

## Notes ##
`verilog-ts-mode` is still not available on MELPA archive.

In case you want to try it or contribute it is needed to download it manually and place it in the same dir as `verilog-ext.el`, or use `straight` with the following recipe:

```elisp
(use-package verilog-ext
  :straight (:host github :repo "gmlarumbe/verilog-ext"
             :files ("verilog-ext.el" "verilog-ts-mode.el" "snippets")))
```