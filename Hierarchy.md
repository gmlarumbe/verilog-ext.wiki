Hierarchy extraction is done via [Verilog-Perl](https://github.com/veripool/verilog-perl) `vhier`.

Visualize with `outline-minor-mode` and `outshine`.

## Installation ##

* For Ubuntu/Debian:
```shell
sudo apt-get install libverilog-perl
```
* Others: https://github.com/veripool/verilog-perl#installation

## Provided functions:

* `verilog-ext-vhier-current-file` for hierarchy extraction
* `vhier-outshine-mode` for hierarchy navigation

## TODO
Current navigation implementation uses `outshine` since it is a very simple method. There are a couple of alternatives to take into consideration to improve current implementation:

* Using the built-in package [hierarchy.el](https://github.com/DamienCassou/hierarchy)

* As an extension to [Treemacs](https://github.com/Alexander-Miller/treemacs): https://github.com/Alexander-Miller/treemacs/blob/master/Extensions.org