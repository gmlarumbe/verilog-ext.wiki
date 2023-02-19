#### Verilog-mode ####

Latest `verilog-mode` version is required since `verilog-ext` relies on much of its functionality to work correctly.
Using [straight](https://github.com/radian-software/straight.el) and [use-package](https://github.com/jwiegley/use-package):
```emacs-lisp
(straight-use-package 'use-package)
(use-package verilog-mode
  :straight (:repo "veripool/verilog-mode"))
```
For other installation methods refer to [verilog-mode](https://github.com/veripool/verilog-mode) installation options.

#### Binaries ####

`verilog-ext` makes use of several binaries as backend engines to support IDE-like functionality. In addition, some third party Emacs Lisp packages serve as frontends for those binaries.

List of required binaries:
- Definitions and references navigation: `global`, `gtags`, `universal-ctags`, `python`, `pygments`
- Jump to parent module: `ag`, `ripgrep`
- Hierarchy extraction: `vhier`
- Linting: `verilator`, `iverilog`, `verible-verilog-lint`, `slang`, `svlint`, `xrun`/`hal`
- LSP: `hdl_checker`, `svlangserver`, `verible-verilog-ls`, `svls`, `veridian`
