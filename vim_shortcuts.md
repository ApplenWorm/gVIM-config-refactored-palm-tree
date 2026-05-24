# Vim Configuration Analysis & Shortcuts

## Directory Analysis
The `/Users/ggjon/Desktop/personal/vim-config/` directory contains the setup for your Vim environment:
- **`vimrc`**: Your core Vim configuration file. It manages plugins (using `vim-plug`), sets editor options (like tabs, UI, and line numbers), and defines custom keymaps.
- **`autoload/`**: Directory where Vim looks for automatically loaded scripts. Your `vimrc` is configured to download `plug.vim` here if it's missing.
- **`pack/`**: Standard Vim 8+ directory for native packages.
- **`repos-plugins.txt`**: A text file likely containing a list of plugins to track or reference.
- **`.gitignore` / `.git/`**: Git tracking for your dotfiles.

---

## Custom Keymaps (from `vimrc`)

Your `vimrc` defines several custom shortcuts, mainly to interact with your installed plugins (NERDTree, YouCompleteMe, and WinManager). Note: `<leader>` is typically the backslash key (`\`) unless you have mapped it otherwise.

### General & UI
| Mode | Shortcut | Action |
|------|----------|--------|
| Normal | `F2` | Toggle **NERDTree** (File Explorer) |
| Normal | `wm` | Toggle **WinManager** (NERDTree + TagList layout) |

### YouCompleteMe (Code Navigation & Autocomplete)
| Mode | Shortcut | Action |
|------|----------|--------|
| Normal | `<leader>gl` | Go to Declaration |
| Normal | `<leader>gf` | Go to Definition |
| Normal | `<leader>gg` | Go to Definition or Declaration |
| Normal | `<leader>jd` | Go to Definition or Declaration |
| Normal | `F4` | Show YCM Diagnostics |
| Normal | `F5` | Force Compile and Diagnostics |
| Insert | `<leader><leader>` | Trigger Omni-Completion (`<C-x><C-o>`) |

**Completion Menu Navigation (Insert Mode):**
When the autocomplete menu (`pum`) is visible, these keys alter their normal behavior:
- `Enter`: Accepts the currently selected completion.
- `Up` / `Down`: Navigates up/down the completion list.
- `PageUp` / `PageDown`: Pages up/down the completion list.

---

## Standard Vim Keymaps (The "Normal" Vim Way)

Here is a curated list of essential standard Vim shortcuts for everyday editing.

### Modes
| Shortcut | Action |
|----------|--------|
| `i` | Enter **Insert** mode before cursor |
| `a` | Enter **Insert** mode after cursor |
| `o` / `O` | Open a new line below/above the current line and enter Insert mode |
| `v` / `V` | Enter **Visual** / **Visual Line** mode |
| `<Ctrl-v>` | Enter **Visual Block** mode |
| `Esc` or `<C-[>` | Return to **Normal** mode |

### Movement
| Shortcut | Action |
|----------|--------|
| `h`, `j`, `k`, `l` | Left, Down, Up, Right |
| `w` / `b` | Jump forward/backward by a word |
| `e` | Jump to the end of a word |
| `0` / `^` / `$` | Jump to start of line / first non-blank character / end of line |
| `gg` / `G` | Jump to the top / bottom of the file |
| `}` / `{` | Jump forward/backward by a paragraph (blank line) |
| `%` | Jump to matching parenthesis/bracket/brace |
| `<C-u>` / `<C-d>` | Scroll Up / Down by half a page |

### Editing (Normal Mode)
| Shortcut | Action |
|----------|--------|
| `x` | Delete character under cursor |
| `dd` | Delete (cut) current line |
| `yy` | Yank (copy) current line |
| `p` / `P` | Paste after/before the cursor |
| `u` / `<C-r>` | Undo / Redo |
| `r` | Replace single character under cursor |
| `cw` | Change word (deletes word and enters Insert mode) |
| `ci"` / `ci(` | Change inside quotes / parentheses |

### Searching
| Shortcut | Action |
|----------|--------|
| `/pattern` | Search forward for "pattern" |
| `?pattern` | Search backward for "pattern" |
| `n` / `N` | Jump to next / previous search match |
| `*` | Search forward for the word under the cursor |

### Window Management
| Shortcut | Action |
|----------|--------|
| `:sp` / `:vsp` | Split window horizontally / vertically |
| `<C-w> h/j/k/l` | Move cursor to left/bottom/top/right split |
| `<C-w> w` | Cycle through open windows |
| `<C-w> =` | Make all splits equal size |
| `:q` / `:wq` | Quit / Save and Quit |
