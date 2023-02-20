## How it works ##
`verilog-ext-mode` sets the Imenu index creation function to `verilog-ext-imenu-index`:
```elisp
(setq-local imenu-create-index-function #'verilog-ext-imenu-index)
```
This function is able to differentiate between RTL and class-based environments (see variable `verilog-ext-file-allows-instances`). For RTL environments it will find instances and functions/tasks. For class-based environments it will find classes and internal/external methods.

## Imenu-list ##
`verilog-ext` adds `imenu-list` as a dependency and binds `M-i` to `verilog-ext-imenu-list`. This has been done in order to be able to visualize some level of nesting (e.g. methods within classes). 

## Other frameworks ##
The enhanced Imenu index extracted by `verilog-ext` can be used by any other completion framework, such as `counsel-imenu`, `consult-imenu` or `helm-imenu`.

## Known issues/limitations ##
For large files it could take a long time for `verilog-ext` to parse it completely and find instances, resulting in long load times. 

Expectations are that `verilog-ts-mode` will solve this issue since `tree-sitter` is able to parse instances many times faster than `verilog-ext`.