## Supported servers ##
- [hdl_checker](https://github.com/suoto/hdl_checker)
- [svlangserver](https://github.com/imc-trading/svlangserver)
- [verible](https://github.com/chipsalliance/verible/tree/master/verilog/tools/ls)
- [svls](https://github.com/dalance/svls)
- [veridian](https://github.com/vivekmalneedi/veridian)

## Requirements ##
* Make sure that Language Server binary you are using is in the $PATH:
  ```shell
  $ which svlangserver
  /usr/local/bin/svlangserver
  ```
* Configure `verilog-ext` to connect to that server:
  * Interactively:
    * For `lsp-mode`: <kbd>M-x</kbd> `verilog-ext-lsp-set-server`<kbd>RET</kbd> `ve-svlangserver`
    * For `eglot`: <kbd>M-x</kbd> `verilog-ext-eglot-set-server`<kbd>RET</kbd> `ve-svlangserver`
  * Programatically:
    ```elisp
    ;; For `lsp-mode':
    (verilog-ext-lsp-set-server 've-svlangserver)
    ;; For `eglot':
    (verilog-ext-eglot-set-server 've-svlangserver)
    ```

