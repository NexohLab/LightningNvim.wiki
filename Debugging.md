# Debugging in this config
This project uses nvim-dap and nvim-dap-ui to debug applications.
Keymappings ( defined in `keymaps.lua )
```lua
map("n", "<F5>", dap.continue)
map("n", "<F9>", dap.step_back)
map("n", "<F10>", dap.step_into)
map("n", "<F11>", dap.step_over)
map("n", "<F12>", dap.step_out)
map("n", "<leader>tb", dap.toggle_breakpoint)
map("n", "<leader>B", function()
	require("dap").set_breakpoint(vim.fn.input("Breakpoint condition: "))
end)
```

> [!NOTE]
> Step will usually not work - this is due limitations of certain adapters

## React
You need to have `vscode-js-debug` installed - I recommend installing it through `:Mason`
1. Go into react file, place breakpoints using `<leader>tb` (tb - toggle breakpoint)
1. Start up Your application (if You haven't already) from cmdline, e.g `npm run dev` and remember the port where Your application is launched, e.g `localhost:5137`
1. Press <F5> key and select `Launch Chrome (nvim-dap)` or `Launch Edge (nvim-dap)`
    * Though my daily driver is zen-browser I am fine with launching debugging in Chrome since it doesn't require installing additional debuggers
1. Enter the port on which the application has been launched, e.g `localhost:5137`

You can now debug Your application
## Java - TODO
## C# - TODO
## Vue - TODO
