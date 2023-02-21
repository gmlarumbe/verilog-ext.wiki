`verilog-ext` automatically configures [apheleia](https://github.com/radian-software/apheleia) package to make use of the `verible-verilog-format` formatter.

## Installation ##

* Download [verible tools](https://github.com/chipsalliance/verible): `verible-verilog-format`
* Make them available to the $PATH

Shell commands example:
```shell
# Download latest release (0.0-2492 at the time of writing)
VERIBLE_GITHUB_URL=https://github.com/chipsalliance/verible
LATEST_RELEASE_URL=releases/download/v0.0-2492-gd122fac8 
LATEST_RELEASE_FILE=verible-v0.0-2492-gd122fac8-Ubuntu-22.04-jammy-x86_64.tar.gz 
cd ~/Downloads
curl -L -o $LATEST_RELEASE_FILE $VERIBLE_GITHUB_URL/$LATEST_RELEASE_URL/$LATEST_RELEASE_FILE
tar xvzf $LATEST_RELEASE_FILE
cd verible-*/bin
export PATH=$PWD:$PATH
```

## Usage

* To format current buffer: <kbd>C-c C-l</kbd> to run `verilog-ext-code-format`
* To automatically format buffer after file saving simply enable `apheleia-mode`: `M-x RET apheleia-mode RET`
* To customize the formatter command:
   * `M-x customize-group RET verilog-ext RET`
   * Set values for formatter variables: `verilog-ext-formatter-column-limit`, `verilog-ext-formatter-indentation-spaces`, `verilog-ext-formatter-line-break-penalty`, etc...

