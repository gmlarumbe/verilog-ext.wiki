## Context aware dwim navigation (do what I mean) ##
Depending on the type of file being edited, the following dwim functions perform different actions.

  * <kbd>C-M-a</kbd> `verilog-ext-nav-beg-of-defun-dwim`
  * <kbd>C-M-e</kbd> `verilog-ext-nav-end-of-defun-dwim`
  * <kbd>C-M-d</kbd> `verilog-ext-nav-down-dwim`
  * <kbd>C-M-u</kbd> `verilog-ext-nav-up-dwim`
  * <kbd>C-M-p</kbd> `verilog-ext-nav-prev-dwim`
  * <kbd>C-M-n</kbd> `verilog-ext-nav-next-dwim`

If current file has a module definition it will be detected as an RTL environment. Otherwise, it will be considered a Verification class-based environment.

  * `verilog-ext-nav-beg-of-defun-dwim` and `verilog-ext-nav-end-of-defun-dwim`
    * RTL
      *  Navigate through 'blocks' (module, interface, program, package, class, function, task, initial, always, generate, property, sequence and \`define)
    * Verification
      *  Navigate through classes and methods
  * `verilog-ext-nav-down-dwim` and `verilog-ext-nav-up-dwim`
    * RTL
      *  Navigate through instances
    * Verification:
      *  Navigate through classes and methods
  * `verilog-ext-nav-prev-dwim` and `verilog-ext-nav-next-dwim`
    * RTL and Verification:
      *  Navigate parenthesized and begin-end expressions or move through paragraphs forward/backward

## Navigate instances inside a module ##
The following functions are defined for instance navigation:
  * `verilog-ext-find-module-instance-fwd`
  * `verilog-ext-find-module-instance-bwd`

However, these are not bound to any key since they are called by `verilog-ext-nav-down-dwim` (<kbd>C-M-d</kbd>) and `verilog-ext-nav-up-dwim` (<kbd>C-M-u</kbd>) respectively, when current file has a module declaration (e.g. RTL code in most cases).

## Jump to definition/references of module at point ##
If point is inside a module instantiation, it is possible to navigate to its definition or references:
  * <kbd>C-c M-.</kbd> `verilog-ext-jump-to-module-at-point-def`
  * <kbd>C-c M-?</kbd> `verilog-ext-jump-to-module-at-point-ref`

This functionality requires setting up a backend for `xref` and add it to `xref-backend-functions`. This can be done in three ways:
* Configuring builtin `xref` backend (see [link](https://github.com/gmlarumbe/verilog-ext/wiki/Xref))
* Configuring LSP (see [link](https://github.com/gmlarumbe/verilog-ext/wiki/Language-Server-Protocol))
* Configuring global and `ggtags-mode`
  * Requires installation of `global`, `ctags` (for definitions) and `python`/`pygments` (for references).
    ```shell
    # For Ubuntu/Debian systems
    sudo apt-get install global universal-ctags python3-pygments
    ```
  * Find complete installation and configuration information [here](https://github.com/leoliu/ggtags#install-global-and-plugins)


## Jump to parent module ##
Running `verilog-ext-workspace-jump-to-parent-module` (<kbd>C-M-.</kbd>) will run `ag` or `ripgrep`, depending on the value of `verilog-ext-jump-to-parent-module-engine`, and will try to find instantiations of current file module definition on current workspace.

To install `ag`:
* For Ubuntu/Debian:
```shell
sudo apt-get install silversearcher-ag
```
* [Manually](https://github.com/ggreer/the_silver_searcher)

To install `ripgrep` you need a version that has PCRE2 support:
* For [Ubuntu/Debian](https://github.com/BurntSushi/ripgrep#installation), the one available via `apt-get` on default PPAs might not have PCRE2 enabled.
Therefore the command below is recommended:
```shell
$ curl -LO https://github.com/BurntSushi/ripgrep/releases/download/13.0.0/ripgrep_13.0.0_amd64.deb
$ sudo dpkg -i ripgrep_13.0.0_amd64.deb
```
* [Manually](https://github.com/BurntSushi/ripgrep)

