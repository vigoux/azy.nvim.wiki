Some examples of usages of `azy.nvim`:

```lua
-- Search in config directory
azy.builtins.files { vim.fn.stdpath 'config' }

-- Search in LSP workspace folders
azy.builtins.files(vim.lsp.buf.list_workspace_folders())
```