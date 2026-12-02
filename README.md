# My Neovim Config

Personal modular Neovim configuration built with Lua and managed via [lazy.nvim](https://github.com/folke/lazy.nvim). Includes a full dependency and setup guide for getting a fresh **Ubuntu** machine ready from scratch, plus a companion tmux config (`tmux_config.txt`).

---

## Repository Structure

```text
~/.config/nvim/
├── init.lua                        # Entry point (loads lua/Neovim_plugins)
├── lazy-lock.json                  # Locked plugin versions
├── tmux_config.txt                 # Companion tmux configuration
├── lua/
│   └── Neovim_plugins/
│       ├── init.lua                # Core module loader
│       ├── lazy.lua                # lazy.nvim bootstrap & plugin specs
│       ├── set.lua                 # Editor options & settings
│       ├── remap.lua               # Custom keymaps
│       ├── colorscheme.lua         # Theme configuration
│       ├── lsp.lua                 # LSP setup
│       ├── lsp-config.lua          # Language server configurations
│       ├── installLsp.lua          # Mason LSP installation settings
│       ├── autocomplete.lua        # nvim-cmp completion setup
│       └── arduino.lua             # Arduino workflow setup
└── after/
    └── plugin/
        ├── arduino.lua             # Arduino plugin overrides/bindings
        ├── comment.lua             # Comment.nvim + ts-context-commentstring
        ├── fugitive.lua            # Git integration (vim-fugitive)
        ├── harpoon.lua             # Quick file navigation
        ├── lsp.lua                 # Post-load LSP bindings/tweaks
        ├── smear_cursor.lua        # Animated cursor trail
        ├── telescope.lua           # Fuzzy finder configuration
        ├── treesitter.lua          # Treesitter parsers & highlighting
        └── undotree.lua            # Visual undo history tree
```

---

## Included Plugins

| Category | Plugins |
| :--- | :--- |
| **Plugin Manager** | `lazy.nvim` |
| **Navigation & Search** | `telescope.nvim`, `telescope-fzf-native.nvim`, `harpoon`, `plenary.nvim` |
| **LSP & Autocompletion** | `nvim-lspconfig`, `mason.nvim`, `mason-lspconfig.nvim`, `nvim-cmp`, `cmp-nvim-lsp`, `cmp-buffer`, `cmp-path` |
| **Syntax & Editing** | `nvim-treesitter`, `Comment.nvim`, `nvim-ts-context-commentstring`, `undotree` |
| **Git & Domain Tools** | `vim-fugitive`, `vimtex` (LaTeX), custom Arduino integration |
| **Themes & Visuals** | `catppuccin-nvim`, `rose-pine`, `nvim-colorizer.lua`, `smear-cursor.nvim` |

---

## Prerequisites & Dependencies (Ubuntu)

Before cloning the config on a fresh machine, install all required system dependencies, runtimes, and plugin tools.

### 1. Core System Packages & CLI Tools

Install core build tools (`build-essential`, `cmake`), search & fuzzy utilities (`ripgrep`, `fd-find`, `fzf`), archive extractors (`unzip`, `tar`, `gzip`), clipboard tools (`xclip`, `wl-clipboard`), and `tmux` in one command:

```bash
sudo apt update
sudo apt install -y \
  git \
  curl \
  wget \
  unzip \
  tar \
  gzip \
  build-essential \
  cmake \
  ripgrep \
  fd-find \
  fzf \
  python3 \
  python3-pip \
  python3-venv \
  xclip \
  wl-clipboard \
  tmux
```

*Why these are needed:*
- `git`, `curl`, `unzip`, `tar`, `gzip` — Required by `lazy.nvim`, `mason.nvim`, and tmux plugins to clone repos and extract binaries.
- `build-essential`, `cmake` — Required to compile `telescope-fzf-native.nvim` and `nvim-treesitter` C parsers.
- `ripgrep`, `fd-find`, `fzf` — Required by `telescope.nvim` for `live_grep`, fast file finding, and fuzzy search.
- `python3`, `python3-pip`, `python3-venv` — Required for Python-based LSP servers, linters, and formatters in Mason.
- `xclip`, `wl-clipboard` — System clipboard providers for X11 and Wayland.
- `tmux` — Terminal multiplexer (companion config included in `tmux_config.txt`).

### 2. Neovim

Install the latest stable release via the official tarball:

```bash
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
sudo rm -rf /opt/nvim-linux-x86_64
sudo tar -C /opt -xzf nvim-linux-x86_64.tar.gz
rm nvim-linux-x86_64.tar.gz
```

*(You will add `/opt/nvim-linux-x86_64/bin` to your `PATH` in Step 5 below.)*

### 3. Node.js & npm (via nvm)

Required for Node-based LSP servers (TypeScript, ESLint, HTML/CSS, JSON, etc.) installed via Mason.

Install [nvm](https://github.com/nvm-sh/nvm) *(check the [releases page](https://github.com/nvm-sh/nvm/releases) for the latest version)*:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
```

Install and activate the latest LTS release:

```bash
nvm install --lts
nvm use --lts
node -v && npm -v
```

### 4. Rust & Tree-sitter CLI

Installed via `cargo` (Rust's package manager) for compiling `nvim-treesitter` grammars.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
cargo install tree-sitter-cli
tree-sitter --version
```

### 5. Shell Configuration (`~/.bashrc`)

Ensure the following lines are added to your `~/.bashrc` so Neovim, `nvm`, `cargo`, and `fzf` keybindings/completions load automatically in every shell session:

```bash
# Neovim PATH
export PATH="$PATH:/opt/nvim-linux-x86_64/bin"

# Rust / Cargo (added automatically by rustup)
. "$HOME/.cargo/env"

# NVM (added automatically by nvm installer)
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

# fzf keybindings & bash completion (Ubuntu apt package paths)
source /usr/share/doc/fzf/examples/key-bindings.bash
source /usr/share/bash-completion/completions/fzf
```

Reload your shell and verify Neovim:

```bash
source ~/.bashrc
nvim --version
```

### 6. Domain-Specific & Font Dependencies

- **DejaVuSansM Nerd Font Mono (Recommended for UI icons):**
  Download and install **DejaVuSansM Nerd Font Mono** from [Nerd Fonts](https://www.nerdfonts.com/font-downloads) into `~/.local/share/fonts`, then set **DejaVuSansM Nerd Font Mono** as your terminal emulator's font:
  ```bash
  mkdir -p ~/.local/share/fonts
  cd ~/.local/share/fonts
  curl -fLO https://github.com/ryanoasis/nerd-fonts/releases/latest/download/DejaVuSansMono.zip
  unzip DejaVuSansMono.zip -d DejaVuSansMono && rm DejaVuSansMono.zip
  fc-cache -fv
  ```

- **LaTeX (`vimtex`):**
  Requires a TeX distribution (such as TeX Live) and a PDF viewer (e.g., Zathura):
  ```bash
  sudo apt install -y texlive-full zathura
  ```
  *(Or install `texlive-latex-base texlive-latex-extra latexmk` for a lighter setup.)*

- **Arduino (`arduino.lua`):**
  Install `arduino-cli` and add your user to the `dialout` group for serial port access:
  ```bash
  curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sudo BINDIR=/usr/local/bin sh
  sudo usermod -aG dialout $USER
  ```
  *(Log out and back in for the `dialout` group change to take effect.)*

### 7. Verify Clipboard Support (X11 / Wayland)

Both `xclip` (X11) and `wl-clipboard` (Wayland) are installed in Step 1—Neovim auto-detects whichever matches your session.

1. **Check your active display server:**
   ```bash
   echo $XDG_SESSION_TYPE
   ```
   *(Prints `x11` or `wayland`. Alternatively: `loginctl show-session $(loginctl | grep $(whoami) | awk '{print $1}') -p Type`)*

2. **Verify Neovim detects the clipboard provider:**
   ```bash
   which xclip wl-copy
   nvim -c 'checkhealth provider'
   ```
   Confirm the clipboard section reports a working provider (`xclip` or `wl-copy`/`wl-paste`) with no warnings.

---

## Installation

### 1. Install Neovim Configuration

1. **Back up any existing Neovim configuration** *(optional)*:
   ```bash
   mv ~/.config/nvim ~/.config/nvim.bak
   ```

2. **Clone this repository:**
   ```bash
   git clone https://github.com/tallguy-ntciti/My-Neovim-Config.git ~/.config/nvim
   ```

3. **Launch Neovim:**
   ```bash
   nvim
   ```
   `lazy.nvim` will bootstrap itself and install all plugins pinned in `lazy-lock.json`.

### 2. Setup Tmux & Tmux Plugins (TPM)

This repo includes a companion tmux configuration in `tmux_config.txt`.

1. **Copy the tmux config to `~/.tmux.conf`:**
   ```bash
   cp ~/.config/nvim/tmux_config.txt ~/.tmux.conf
   ```

2. **Install [TPM (Tmux Plugin Manager)](https://github.com/tmux-plugins/tpm):**
   ```bash
   git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
   ```

3. **Start tmux and reload the configuration:**
   ```bash
   tmux
   tmux source ~/.tmux.conf
   ```

4. **Install configured tmux plugins:**
   Inside tmux, press your tmux prefix key (default `Ctrl+b`, or your custom prefix defined in `tmux_config.txt`) followed by `I` (**capital I** — `Prefix + Shift + i`) to fetch and install all plugins listed in `~/.tmux.conf`.

---

## Post-Install Checklist

- [ ] Run `:checkhealth` inside Neovim and confirm there are no critical errors.
- [ ] Run `:Mason` to verify language servers, linters, and formatters finish installing cleanly.
- [ ] Test `fzf` shell keybindings (`Ctrl+r` for history search, `Ctrl+t` for file search) in bash.
- [ ] Test system clipboard sync (`"+yy` in Neovim, then paste into another app; copy externally and paste with `"+p`).
- [ ] Test Telescope file finding and live grep to confirm `ripgrep`, `fzf`, and `telescope-fzf-native` compiled properly.
- [ ] Verify tmux plugins installed cleanly via `Prefix + I`.
- [ ] Review `lua/Neovim_plugins/remap.lua`, `set.lua`, `installLsp.lua`, and `after/plugin/treesitter.lua` to customize keymaps, LSP servers, or language parsers.

## Notes

- **Fresh machines:** None of the system prerequisites above are bundled in this repo—re-run the Prerequisites & Dependencies section when setting up a new machine.
- **Multiple shells:** If you switch between `bash` and `zsh`, make sure `/opt/nvim-linux-x86_64/bin`, `nvm`, `cargo`, and the shell-specific `fzf` scripts are configured in both rc files.
