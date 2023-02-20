* Hierarchy extraction via [Verilog-Perl](https://github.com/veripool/verilog-perl) `vhier`
* Visualize/navigate with `verilog-ext-vhier-mode`, based on `outline-minor-mode` and `outshine`

## Installation ##

* For Ubuntu/Debian:
```shell
sudo apt-get install libverilog-perl
```
* Others: https://github.com/veripool/verilog-perl#installation

## Provided functions and customization:

### Extraction
By default `verilog-ext-vhier-current-file` will look at the list of current Verilog open buffers and their corresponding directories to search for modules. In case there is some missing module or an error related with compilation order, you can customize the variable `verilog-ext-vhier-command-file` and set a command file that can include a list of the files/includes used for hierarchy extraction, according to [`vhier` syntax](https://metacpan.org/pod/vhier). E.g:
```elisp
(setq verilog-ext-vhier-command-file "~/my-verilog-project/commands.f")
```

And being the content of `commands.f`:
```
-y ~/my-verilog-project/some-not-found-dir
~/my-verilog-project/src/my_pkg.sv
+define+SYNTHESIS+0
```
After extracting the hierarchy the output will be dumped in directory "vhier" to a file named same as current top module. To customize the output file path you can set the variable `verilog-ext-vhier-output-file`.   

### Navigation ###
Hierarchy navigation is done through the minor-mode `verilog-ext-vhier-mode`. It is based on `outshine-mode` and creates the following keybindings:
* Hide/Show
  * <kbd>a</kbd> `outline-show-all`
  * <kbd>i</kbd> `outline-show-children`
  * <kbd>h</kbd> `outline-show-children`
  * <kbd>l</kbd> `vhier-hide-sublevels`
  * <kbd>I</kbd> `outline-show-branches`
  * <kbd>\;</kbd> `outline-hide-other`
* Movement
  * <kbd>u</kbd> `vhier-up-heading`
  * <kbd>C-c C-u</kbd> `vhier-up-heading`
  * <kbd>n</kbd> `vhier-next-visible-heading`
  * <kbd>j</kbd> `vhier-next-visible-heading`
  * <kbd>p</kbd> `vhier-previous-visible-heading`
  * <kbd>k</kbd> `vhier-previous-visible-heading`
  * <kbd>C-c C-n</kbd> `vhier-forward-same-level`
  * <kbd>C-c C-p</kbd> `vhier-backward-same-level`
* Jump
  * <kbd>o</kbd> `verilog-ext-vhier-outline-jump-to-file`
  * <kbd>RET</kbd> `verilog-ext-vhier-outline-jump-to-file`
  * <kbd>C-j</kbd> `verilog-ext-vhier-outline-jump-to-file`




## TODO
Current navigation implementation uses `outshine` since it is a very simple method. There are a couple of alternatives to take into consideration to improve current implementation:

* Using the built-in package [hierarchy.el](https://github.com/DamienCassou/hierarchy)

* As an extension to [Treemacs](https://github.com/Alexander-Miller/treemacs): https://github.com/Alexander-Miller/treemacs/blob/master/Extensions.org