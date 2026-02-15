# .emacs.d

A personal Emacs configuration focused on modern development workflow with Vim-style editing.

## Features

- **Evil Mode** - Vim-style modal editing
- **Helm** - Incremental completion and selection narrowing
- **Projectile** - Project management and navigation
- **Doom Theme** - Modern dark theme
- **Neotree** - File tree explorer
- **Flycheck** - Syntax checking
- **Which Key** - Displays available keybindings
- **Language Support** - JavaScript, TypeScript, JSON, Markdown

## Prerequisites

### Install Iosevka Font

Download and install from [Iosevka Font](https://github.com/be5invis/Iosevka#installation)

### Optional Dependencies

- [Ripgrep](https://github.com/BurntSushi/ripgrep) - For fast searching with `helm-rg`
- [EditorConfig](http://editorconfig.org/) - For consistent coding style

## Installation

### Backup Current Config

```shell
mv ~/.emacs.d/ ~/.emacs.d.old
```

### Clone Repository

```shell
git clone git@github.com:AungMyoKyaw/.emacs.d.git ~/.emacs.d
```

### Start Emacs

On first launch, Emacs will automatically download and install all required packages.

## Keybindings

| Key | Action |
|-----|--------|
| `SPC SPC` | Helm M-x (command palette) |
| `SPC pf` | Find file in project |
| `SPC pp` | Switch project |
| `SPC pb` | Switch buffer |
| `SPC /` | Ripgrep search |
| `SPC bb` | Buffer list |
| `SPC ft` | Toggle file tree |
| `SPC wl/wh/wk/wj` | Window navigation |
| `SPC w/` | Split window right |
| `SPC w-` | Split window below |
| `SPC at` | Open terminal |
| `F8` | Toggle Neotree |
| `jj` | Exit insert mode (evil-escape) |

## Customization

Edit `init.el` to customize:

- `projectile-project-search-path` - Set your project directories
- Font size in `(font . "Iosevka-22")`
- Theme in `(load-theme 'doom-one t)`

## License

[MIT](./LICENSE)
