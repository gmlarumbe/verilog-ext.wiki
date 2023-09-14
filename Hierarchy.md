# Configuration

First make sure that `hierarchy` has been included in `verilog-ext-feature-list` before running `verilog-ext-mode-setup`.

`verilog-ext` supports three different backends to extract the hierarchy
(`builtin`, `tree-sitter` and `vhier`) and two different frontends to display it
(`hierarchy.el` and `outshine`).

By default the `builtin` backend with the `hierarchy.el` frontend will be chosen.

Example usage:

- First setup [workspace](https://github.com/gmlarumbe/verilog-ext/#workspace) and proper variable values:

  ``` elisp
  ;; These are the default values, unless vhier is in the $PATH
  (setq verilog-ext-hierarchy-backend 'builtin)
  (setq verilog-ext-hierarchy-frontend 'hierarchy)
  ```

- Second, analyze the hierarchy of your [workspace](https://github.com/gmlarumbe/verilog-ext/#workspace) by one of these two methods:

   * `M-x verilog-ext-workspace-hierarchy-parse RET`
   * `M-x verilog-ext-workspace-hierarchy-parse-async RET`

- And finally extract it by running:

    * <kbd>C-c C-v</kbd> `verilog-ext-hierarchy-current-buffer`

# Backends

## Builtin
Uses internal Emacs lisp SystemVerilog parser to generate a database of current [workspace](https://github.com/gmlarumbe/verilog-ext/#workspace) modules to extract the hierarchy.
This is the default backend unless `vhier` binary is in the $PATH.

It is needed to set [workspace](https://github.com/gmlarumbe/verilog-ext/#workspace) variables for file parsing and analyze project modules through one of these methods:

   * `M-x verilog-ext-workspace-hierarchy-parse RET`
   * `M-x verilog-ext-workspace-hierarchy-parse-async RET`

A hierarchy database will be created and cached so that it is kept for future sessions.

- Pros:
  - Easy to setup

- Cons:
  - Slower for large projects
  - Does not perform elaboration (e.g will not expand generate blocks)

To configure it explicitly:

``` elisp
(setq verilog-ext-hierarchy-backend 'builtin)
```

If you need to override the default search of current [workspace](https://github.com/gmlarumbe/verilog-ext/#workspace) files:
``` elisp
(setq verilog-ext-hierarchy-builtin-dirs '("/my/dir/to/analyze1" "/my/dir/to/analyze2""))
```

## Tree-sitter
Uses Tree-sitter parser to generate a database of current [workspace](https://github.com/gmlarumbe/verilog-ext/#workspace) modules to extract the hierarchy.

- Pros:
  - Much faster than `builtin`

- Cons:
  - Requires [setting up `tree-sitter`](https://github.com/gmlarumbe/verilog-ts-mode#requirements)
  - Does not perform elaboration (e.g will not expand generate blocks)

``` elisp
(setq verilog-ext-hierarchy-backend 'tree-sitter)
```


## Verilog-Perl vhier
[Verilog-Perl](https://github.com/veripool/verilog-perl) `vhier` is a mature tool that reads the Verilog files
passed on the command line and outputs a tree of all of the filenames, modules, and cells referenced by that file.

### Installation:

   * For Ubuntu/Debian:
   ```shell
   sudo apt-get install libverilog-perl
   ```
   * Others: https://github.com/veripool/verilog-perl#installation

### Pros and cons:

   - Pros:
     - Elaborates the design
     - Faster and more reliable

   - Cons:
     - Requires external tool
     - Harder to configure


### Configuration

To configure it explicitly:

``` elisp
(setq verilog-ext-hierarchy-backend 'vhier)
```

By default `verilog-ext-hierarchy-current-buffer` with the `vhier`
backend will look at the list of current Verilog open buffers and
their corresponding directories to search for modules. If you do not want
to include these in the `vhier` search simply set the customizable variable
`verilog-ext-hierarchy-vhier-use-open-buffers` to nil.

In case there is some missing module or an error related with
compilation order, you can customize the variable
`verilog-ext-hierarchy-vhier-command-file` and set a command file that
can include a list of the files/includes used for hierarchy
extraction, according to [`vhier` syntax](https://metacpan.org/pod/vhier). E.g:

```elisp
(setq verilog-ext-hierarchy-vhier-command-file "~/my-verilog-project/commands.f")
```

And being the content of `commands.f`:

```
-y ~/my-verilog-project/some-not-found-dir
~/my-verilog-project/src/my_pkg.sv
+define+SYNTHESIS+0
```


# Frontends

## hierarchy.el
The [hierarchy](https://github.com/DamienCassou/hierarchy) package is integrated into Emacs core since 28.1.

`verilog-ext` provides the major mode `verilog-ext-hierarchy-twidget-nav-mode` to navigate the hierarchy with the following keybindings:

   * <kbd>SPC</kbd> `widget-button-press`
   * <kbd>C-n</kbd> `widget-forward`
   * <kbd>n</kbd>   `widget-forward`
   * <kbd>j</kbd>   `widget-forward`
   * <kbd>C-p</kbd> `widget-backward`
   * <kbd>p</kbd>   `widget-backward`
   * <kbd>k</kbd>   `widget-backward`
   * <kbd>o</kbd>   `verilog-ext-hierarchy-twidget-nav-open-other-window`
   * <kbd>C-o</kbd> `verilog-ext-hierarchy-twidget-nav-open-other-window`
   * <kbd>C-j</kbd> `verilog-ext-hierarchy-twidget-nav-open`

## Outshine
The [outshine](https://github.com/alphapapa/outshine) package brings the look and feel of Org Mode to other major modes.

`verilog-ext` provides the major mode `verilog-ext-hierarchy-outshine-nav-mode` to navigate the hierarchy with the following keybindings:

* Hide/Show
  * <kbd>a</kbd>       `outline-show-all`
  * <kbd>i</kbd>       `outline-show-children`
  * <kbd>h</kbd>       `outline-show-children`
  * <kbd>l</kbd>       `verilog-ext-hierarchy-outshine-nav-hide-sublevels`
  * <kbd>I</kbd>       `outline-show-branches`
  * <kbd>;</kbd>       `outline-hide-other`
* Movement
  * <kbd>u</kbd>       `verilog-ext-hierarchy-outshine-nav-up-heading`
  * <kbd>C-c C-u</kbd> `verilog-ext-hierarchy-outshine-nav-up-heading`
  * <kbd>n</kbd>       `verilog-ext-hierarchy-outshine-nav-next-visible-heading`
  * <kbd>j</kbd>       `verilog-ext-hierarchy-outshine-nav-next-visible-heading`
  * <kbd>p</kbd>       `verilog-ext-hierarchy-outshine-nav-previous-visible-heading`
  * <kbd>k</kbd>       `verilog-ext-hierarchy-outshine-nav-previous-visible-heading`
  * <kbd>C-c C-n</kbd> `verilog-ext-hierarchy-outshine-nav-forward-same-level`
  * <kbd>C-c C-p</kbd> `verilog-ext-hierarchy-outshine-nav-backward-same-level`
* Jump
  * <kbd>o</kbd>       `verilog-ext-hierarchy-outshine-jump-to-file-other-window`
  * <kbd>C-o</kbd>     `verilog-ext-hierarchy-outshine-jump-to-file-other-window`
  * <kbd>RET</kbd>     `verilog-ext-hierarchy-outshine-jump-to-file`
  * <kbd>C-j</kbd>     `verilog-ext-hierarchy-outshine-jump-to-file`



