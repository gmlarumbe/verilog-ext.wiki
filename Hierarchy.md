# Info #

Hierarchy extraction is done via [Verilog-Perl](https://github.com/veripool/verilog-perl) `vhier`.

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
Current navigation implementation uses `outshine` since it is a very simple method. There are a couple of alternatives to take in consideration to improve this:

* Ideally the hierarchy could be shown by using the built-in package [hierarchy.el](https://github.com/DamienCassou/hierarchy). There are some [examples](https://emacs.cafe/emacs/guest-post/2017/06/26/hierarchy.html).

* As an extension to [Treemacs](https://github.com/Alexander-Miller/treemacs): https://github.com/Alexander-Miller/treemacs/blob/master/Extensions.org