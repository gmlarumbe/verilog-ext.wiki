## Supported servers ##
- [hdl_checker](https://github.com/suoto/hdl_checker)
- [svlangserver](https://github.com/imc-trading/svlangserver)
- [verible](https://github.com/chipsalliance/verible/tree/master/verilog/tools/ls)
- [svls](https://github.com/dalance/svls)
- [veridian](https://github.com/vivekmalneedi/veridian)
- [slang-server](https://github.com/hudson-trading/slang-server)
- [vide](https://github.com/pascal-lab/vide)

## Requirements ##
* Make sure that Language Server binary you are using is in the $PATH:
  ```shell
  $ which svlangserver
  /usr/local/bin/svlangserver
  ```
* Configure `verilog-ext` to connect to that server:
  * Interactively:
    * For `lsp-bridge`: <kbd>M-x</kbd> `verilog-ext-lsp-bridge-set-server`<kbd>RET</kbd> `ve-svlangserver`
    * For `lsp-mode`: <kbd>M-x</kbd> `verilog-ext-lsp-set-server`<kbd>RET</kbd> `ve-svlangserver`
    * For `eglot`: <kbd>M-x</kbd> `verilog-ext-eglot-set-server`<kbd>RET</kbd> `ve-svlangserver`
    * For `lspce`: <kbd>M-x</kbd> `verilog-ext-lspce-set-server`<kbd>RET</kbd> `ve-svlangserver`
  * Programatically:
    ```elisp
    ;; For `lsp-bridge:
    (verilog-ext-lsp-bridge-set-server 've-svlangserver)
    ;; For `lsp-mode':
    (verilog-ext-lsp-set-server 've-svlangserver)
    ;; For `eglot':
    (verilog-ext-eglot-set-server 've-svlangserver)
    ;; For `lspce':
    (verilog-ext-lspce-set-server 've-svlangserver)
    ```

## Configuration ##
Depending on the Language Server you are using different configuration
methods exist, such as YAML, JSON or TOML files placed at the
project root. To know how to configure each Language Server refer to
their respective documentation.

### svlangserver ##
Configuration of `svlangserver` can be done exclusively through Emacs customization.

* `lsp-mode` provides the variables `lsp-clients-svlangserver-*`
  *  `M-x customize-group RET lsp-verilog RET`
* `verilog-ext-eglot` provides the variables `verilog-ext-eglot-svlangserver-*`
  *  `M-x customize-group RET verilog-ext-eglot RET`
* `verilog-ext-lspce` provides the variables `verilog-ext-lspce-svlangserver-*`
  *  `M-x customize-group RET verilog-ext-lspce RET`

In addition, some functions are defined to execute server commands to build the index and extract the hierarchy:
* Provided by `lsp-mode`:
  * `lsp-clients-svlangserver-build-index`
  * `lsp-clients-svlangserver-report-hierarchy`
* Provided by `eglot` and `verilog-ext`:
  * `verilog-ext-eglot-svlangserver-build-index`
  * `verilog-ext-eglot-svlangserver-report-hierarchy`
* Provided by `lspce` and `verilog-ext`:
  * `verilog-ext-lspce-svlangserver-build-index`
  * `verilog-ext-lspce-svlangserver-report-hierarchy`

`lsp-bridge` provides the configuration file `langserver/svlangserver.json`. Set the value that better suits
your needs in the `settings` field:

``` json
  "settings": {
    "systemverilog.includeIndexing": ["**/*.{sv,svh}"],
    "systemverilog.excludeIndexing": ["test/**/*.sv*"],
    "systemverilog.defines" : [],
    "systemverilog.launchConfiguration": "verilator -sv -Wall --lint-only",
    "systemverilog.formatCommand": "verible-verilog-format"
  }
```

