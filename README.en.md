# cmux.vim

A Vim plugin for sending file references from Vim to AI CLI (Claude Code / Gemini CLI) on [cmux](https://github.com/manaflow-ai/cmux).

> 한국어판: [README.md](README.md)

## Features

- Send current file path to AI CLI as an `@mention` reference
- Send with cursor line number
- Send visually selected line range
- Send raw text from a visual selection (handy when terminal IME makes typing Korean / CJK awkward)
- Compose prompts in a scratch buffer and send them in one shot
- Auto-detect Claude Code / Gemini CLI surface

## Installation

### vim-plug

```vim
Plug 'gaebalai/cmux.vim'
```

### Manual

```bash
git clone https://github.com/gaebalai/cmux.vim.git ~/.vim/pack/plugins/start/cmux.vim
```

## Update

### vim-plug

```vim
:PlugUpdate cmux.vim
```

### Manual

```bash
git -C ~/.vim/pack/plugins/start/cmux.vim pull
```

## Usage

Open two tabs in cmux — one for Vim and the other for AI CLI (Claude Code or Gemini CLI).

### Key Mappings

| Key | Mode | Action | Example |
|-----|------|--------|---------|
| `<Leader>c` | Normal | Send file reference | `@src/main.ts ` |
| `<Leader>c` | Visual | Send file + line range | `@src/main.ts:L42-55 ` |
| `<Leader>cs` | Visual | Send selected text as raw input | (the selected lines) |
| `<Leader>cp` | Normal | Open prompt scratch buffer | (see below) |

The default mappings can be customized via `<Plug>` mappings (see below).
The AI CLI surface is auto-detected on the first invocation.

### Korean / CJK input helper

Typing Hangul (or other CJK) directly into a terminal-hosted AI CLI can be flaky
because of IME composition glitches. Two workflows bypass that by composing in
Vim — where IME works reliably — and sending the finished text via `cmux send`:

- **Visual selection** — select lines in Vim, press `<Leader>cs` (or
  `:'<,'>CmuxSendSelection`). Multi-line selections are preserved using
  `shift+enter`, so the prompt is not submitted halfway through.
- **Prompt scratch buffer** — press `<Leader>cp` (or `:CmuxPrompt`). A
  throwaway buffer opens; write your prompt freely (lines starting with `#`
  are stripped), then `:w` or `:CmuxPromptSend` to send. `:CmuxPromptCancel`
  (or `:q!`) discards it.

### Commands

| Command | Description |
|---------|-------------|
| `:CmuxSendFile` | Send file path |
| `:CmuxSendPos` | Send file path + line number |
| `:'<,'>CmuxSendRange` | Send file path + line range |
| `:'<,'>CmuxSendSelection` | Send selected lines as raw text |
| `:CmuxPrompt` | Open a scratch buffer for composing a prompt |
| `:CmuxPromptSend` | (inside the prompt buffer) send the buffer contents |
| `:CmuxPromptCancel` | (inside the prompt buffer) discard the buffer |
| `:CmuxDetect` | Re-detect AI CLI surface |
| `:CmuxSetSurface` | Manually set surface ID |

## Configuration

```vim
" Manually specify target surface (usually not needed due to auto-detection)
let g:cmux_surface = 'surface:2'

" Automatically focus the target surface pane after sending (default: 1)
let g:cmux_auto_focus = 0

" Automatically press Enter after sending (default: 0)
let g:cmux_auto_enter = 1
```

## Customizing Key Mappings

If you define `<Plug>` mappings in your `.vimrc`, the default `<Leader>c` bindings are automatically disabled.

```vim
nmap <Leader>c  <Plug>(cmux-send-file)
nmap <Leader>p  <Plug>(cmux-send-pos)
vmap <Leader>c  <Plug>(cmux-send-range)
vmap <Leader>cs <Plug>(cmux-send-selection)
nmap <Leader>cp <Plug>(cmux-prompt)
```

## Prerequisites

- [cmux](https://github.com/manaflow-ai/cmux) must be installed
- Vim and AI CLI (Claude Code or Gemini CLI) must be running on cmux

## License

[MIT](LICENSE) © 2026 gaebalai
