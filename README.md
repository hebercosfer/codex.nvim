# codex.nvim

`codex.nvim` connects Neovim to Codex through the Codex App Server while keeping the Codex terminal UI as the primary interface. Neovim starts a local `codex app-server` WebSocket endpoint, opens `codex --remote ...` in a terminal split or float, and keeps a lightweight control client attached for App Server actions.

The result is a terminal-first workflow with IDE context. Visual selections are inserted as compact file-range references, visible references are resolved into hidden source context when the prompt is submitted, and Neovim-originated prompts include active-buffer context. Codex apps, skills, MCP servers, approvals, and model selection continue to come from the normal Codex configuration and App Server APIs.

## About this plugin

codex.nvim started as [johnseth97/codex.nvim](https://github.com/johnseth97/codex.nvim), the original Neovim plugin for OpenAI Codex. [coalio/codex.nvim](https://github.com/coalio/codex.nvim), by Coal, continues that work and provides the App Server integration this plugin is built on. This repository is a fork of coalio's project, maintained by Heber Costa Ferreira as [hebercosfer/codex.nvim](https://github.com/hebercosfer/codex.nvim). Credit to johnseth97 and Coal for the foundation.

The fork is being improved to track the latest Codex releases and to integrate more closely with Neovim. [coder/claudecode.nvim](https://github.com/coder/claudecode.nvim) is the reference for how a Neovim plugin wraps a coding agent's CLI: its terminal handling, its keymaps and its compatibility checks.

## Features

- Terminal UI backed by a local App Server WebSocket transport.
- The terminal pane opens immediately; App Server startup and TUI connection happen asynchronously.
- Multiple Codex terminal sessions can share the pane, with a native right-side session tab column.
- Visual/range `:CodexSend` without a second prompt; no-argument sends insert an `@file#Lx-Ly` reference into the Codex prompt and leave the user in control.
- Submit-time hidden source injection through `thread/inject_items` for visible `@file#Lx-Ly` or `file#Lx-Ly` prompt references.
- Active-buffer context on Neovim-originated prompts.
- App Server thread tracking, so explicit sends use the active terminal thread after the TUI connects.
- App Server approvals for commands, file changes, user-input requests, and MCP elicitations.
- Codex app, skill, model, and MCP inventory commands.
- Optional buffer transcript mode for App Server debugging and a legacy raw terminal backend.

## Requirements

- Neovim with LuaJIT.
- Codex CLI available either on Neovim's `PATH` or from your login/interactive shell startup files. If your editor is launched outside a shell, codex.nvim asks your configured shell to resolve bare commands like `codex` before starting jobs.

Install Codex with npm:

```bash
npm install -g @openai/codex
```

Codex authentication, MCP servers, apps, skills, sandboxing, approvals, and model defaults are configured through `~/.codex/config.toml` and the usual Codex login flows.

Useful Codex references:

- <https://developers.openai.com/codex/app-server>
- <https://developers.openai.com/codex/cli/features#connect-the-tui-to-a-remote-app-server>
- <https://developers.openai.com/codex/config-reference>

## Installation

Example with `lazy.nvim`:

```lua
return {
  'hebercosfer/codex.nvim',
  cmd = {
    'Codex',
    'CodexToggle',
    'CodexResume',
    'CodexSession',
    'CodexFocus',
    'CodexSend',
    'CodexSession',
    'CodexYolo',
    'CodexAdd',
    'CodexMcp',
    'CodexApps',
    'CodexSkills',
  },
  keys = {
    {
      '<leader>cc',
      function()
        require('codex').toggle()
      end,
      desc = 'Toggle Codex',
      mode = { 'n', 't' },
    },
    {
      '<leader>cs',
      function()
        vim.cmd('CodexSend')
      end,
      desc = 'Send selection to Codex',
      mode = { 'n', 'v' },
    },
  },
  opts = {
    backend = 'app_server',
    panel = true,
    track_selection = true,
    app_server = {
      ui = 'terminal',
      auto_start = true,
      open_terminal = true,
      experimental = true,
      dynamic_tools = true,
      enable_features = { 'apps' },
    },
  },
}
```

## Commands

- `:Codex` opens or toggles Codex. With arguments or a visual range, it sends a prompt.
- `:CodexToggle` toggles the Codex terminal.
- `:CodexResume` resumes the most recent Codex session for the current workspace.
- `:CodexSession` opens and focuses the Codex terminal, entering insert mode when the TUI is running.
- `:CodexFocus` focuses the Codex terminal and enters insert mode when the TUI is running.
- `:CodexSend [prompt]` sends a prompt. From visual mode or with a range, a prompt argument submits that prompt with an `@file#Lx-Ly` reference. Without a prompt argument, Codex inserts the reference into the TUI input and does not submit.
- `:CodexSession new` opens a separate numbered Codex terminal session. `:CodexSession 2` selects session 2.
- The right-side session tab column shows numbered sessions like `(1)` and `(2)`. Clicking a number selects that session without focusing the tab column.
- `:CodexYolo` opens a new Codex terminal session with Codex YOLO mode (`--dangerously-bypass-approvals-and-sandbox`).
- `:CodexAdd [path] [start_line] [end_line]` stages a file, directory, or selection as context for the next Neovim-originated prompt.
- `:CodexNew` asks the terminal UI to start a fresh thread.
- `:CodexInterrupt` interrupts the active turn.
- `:CodexSelectModel` chooses a model from `model/list`.
- `:CodexApps` adds an app connector mention to the next prompt.
- `:CodexSkills` adds a skill to the next prompt.
- `:CodexMcp` shows configured MCP servers and tools.
- `:CodexReloadMcp` reloads Codex MCP server configuration.
- `:CodexStop` stops the local App Server process.

## Default Mappings

Mappings are configurable through `setup({ keymaps = ... })`. Only the keys you set are overridden; omitted keys keep their defaults. Set an individual entry to `false` or `''` to skip that mapping, or set `keymaps = false` to install no mappings at all.

Inside the Codex window the leader mappings are disabled in normal and terminal mode alike; `<C-q>` is the way out. In the Codex terminal buffer, `<C-n>` and `<C-p>` switch to the next and previous sessions, wrapping at either end. These mappings are local to Codex, so your mappings elsewhere in Neovim are unchanged. While the Codex window is focused, these keys replace the TUI's line-edge shortcuts; use `<Home>` and `<End>` to move to the start or end of a line.

| Mapping | Modes | Config key | Action |
| --- | --- | --- | --- |
| `<leader>cc` | Normal | `keymaps.toggle` | Toggle the Codex pane without changing the selected session. |
| `<leader>cC` | Normal | `keymaps.open` | Toggle the Codex pane. If sessions already exist, this does not create a new one. |
| `<leader>cs` | Normal, Visual | `keymaps.send` | Send the prompt or selected range to the currently selected session. |
| `<leader>cn` | Normal | `keymaps.session_new` | Open a new numbered Codex session. |
| `<C-n>` | Codex terminal (Normal, Terminal) | `keymaps.session_next` | Select the next session, wrapping to the first. |
| `<C-p>` | Codex terminal (Normal, Terminal) | `keymaps.session_previous` | Select the previous session, wrapping to the last. |
| `<leader>cy` | Normal | `keymaps.yolo` | Open a new Codex session with YOLO mode. |
| `<leader>ca` | Normal | `keymaps.diff_accept` | Accept and apply the current Codex diff. |
| `<leader>cd` | Normal | `keymaps.diff_reject` | Reject and discard the current Codex diff. |
| `<C-q>` | Codex terminal/buffer | `keymaps.quit` | Close the Codex pane. |
| `<C-c>` | App Server buffer UI | `keymaps.interrupt` | Interrupt the active turn in buffer UI mode. In terminal UI mode, `<C-c>` is left to Codex itself. |

## Selection Workflow

In visual mode, run:

```vim
:'<,'>CodexSend
```

The selection is sent without asking for another prompt. With no command arguments, the selected range is inserted into the Codex TUI input as a compact reference:

```text
@analytics/report_exports.py#L697-L703
```

The inserted reference remains editable text in the Codex prompt. When the prompt is submitted, codex.nvim parses visible line references such as `@file#Lx-Ly` and `file#Lx-Ly`, then injects the referenced source into the App Server thread before Codex receives the turn. Removing a reference before submitting also removes its hidden source injection. Supplying text after the command submits that text with the same compact selection reference:

```vim
:'<,'>CodexSend Explain this code and suggest a refactor
```

Normal-mode prompts include the active file path, cursor position, filetype, dirty state, and line count so Codex has editor orientation without needing a separate question. The Codex TUI does not currently expose the same live `selection_changed` channel that OpenClaude uses, so codex.nvim tracks editor state locally and sends it when Neovim initiates a prompt or selection reference.

## Configuration

```lua
require('codex').setup({
  backend = 'app_server',
  cmd = 'codex', -- or an absolute path / command list if you do not want shell resolution
  model = nil,
  autoinstall = true,
  panel = false,
  width = 0.8, -- fraction of the editor for the floating window
  height = 0.8,
  min_width = 80, -- cells; the float never gets narrower (capped at the editor)
  min_height = 24, -- lines; the float never gets shorter (capped at the editor)
  panel_width = 0.25, -- fraction of the columns when panel = true
  border = 'rounded',
  title = ' Codex ', -- centered on the float's border; false for none
  title_pos = 'center',
  track_selection = true,
  include_active_buffer_context = true,
  visual_demotion_delay_ms = 50,
  selection_prompt = 'Use the selected Neovim context.',
  keymaps = {
    toggle = '<leader>cc',
    open = '<leader>cC',
    session_new = '<leader>cn',
    session_next = '<C-n>',
    session_previous = '<C-p>',
    yolo = '<leader>cy',
    quit = '<C-q>',
    send = '<leader>cs',
    diff_accept = '<leader>ca',
    diff_reject = '<leader>cd',
    interrupt = '<C-c>',
  },
  session_list = {
    width = 7,
  },
  app_server = {
    ui = 'terminal',
    listen = 'stdio://',
    port = nil,
    port_range = { min = 45000, max = 45999 },
    experimental = true,
    auto_start = true,
    dynamic_tools = true,
    open_terminal = true,
    editor_instructions = true,
    service_name = 'codex_nvim',
    approval_policy = nil,
    sandbox = nil,
    enable_features = { 'apps' },
    mcp_status_detail = 'toolsAndAuthOnly',
  },
})
```

For example, to move the defaults under `<leader>x` and disable YOLO:

```lua
require('codex').setup({
  keymaps = {
    toggle = '<leader>xc',
    open = '<leader>xC',
    send = '<leader>xs',
    session_new = '<leader>xn',
    yolo = false,
  },
})
```

codex.nvim leaves Codex TUI's Vim-mode setting to the user's Codex configuration. The default App Server terminal window enters Neovim's terminal input mode when raised.

When `backend = 'app_server'` and `app_server.dynamic_tools = true`, codex.nvim exposes its Neovim tools through a local MCP bridge in both terminal and buffer UI modes. The bridge starts with the App Server by default. Sessions opened through codex.nvim receive the socket path directly; the bridge also publishes a private registry record so a global Codex MCP server can discover it. This makes tools such as `openDiff` available without changing Codex's sandbox or approval settings, and Codex may still choose its own editing tools. Setting `dynamic_tools = false` disables the bridge.

When `openDiff` presents a proposal, codex.nvim opens a native side-by-side Neovim diff in a temporary tab. Save the proposal with `:w` or `:CodexDiffAccept` to apply it; close with `:q` or `:cq`, or run `:CodexDiffReject`, to discard it. The temporary diff tab closes after either decision, and the Codex floating window is restored.

The App Server bridge also publishes a private, short-lived registry entry while Neovim is running. To expose the same tools to Codex CLI sessions started outside codex.nvim, add a global MCP server entry and replace the example plugin path with your installation path:

```toml
[mcp_servers.codex_nvim]
command = "nvim"
args = ["--headless", "--clean", "-l", "/path/to/codex.nvim/lua/codex/mcp_stdio.lua"]
enabled = true
```

The bundled helper discovers the active bridge by workspace. It requires codex.nvim's App Server backend to be running with `dynamic_tools = true`; the default configuration starts it automatically. Sessions opened through codex.nvim continue to receive their socket path directly and do not need this global entry. codex.nvim does not write this setting into the persistent Codex configuration.

Set `app_server.ui = 'buffer'` to use the App Server transcript buffer for debugging. Set `backend = 'terminal'` to use the legacy raw `codex` terminal wrapper without App Server integration.

## Statusline

`require('codex').status()` returns a lualine-compatible component. `require('codex').statusline()` returns a compact string for custom statuslines.
