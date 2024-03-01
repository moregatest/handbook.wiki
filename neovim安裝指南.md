# Ubuntu
---

# Neovim 與 Vim-plug 安裝指南 (Ubuntu)

## Neovim 安裝

### 步驟 1: 添加 Neovim PPA

為了獲得最新版的 Neovim，我們首先需要添加官方的 Personal Package Archive (PPA) 到你的系統中。打開終端機並執行以下命令：

```bash
sudo add-apt-repository ppa:neovim-ppa/stable
sudo apt-get update
```

### 步驟 2: 安裝 Neovim

添加 PPA 之後，你就可以安裝 Neovim 了。在終端機中執行以下命令來安裝 Neovim：

```bash
sudo apt-get install neovim
```

### 步驟 3: 驗證安裝

安裝完成後，你可以透過執行 `nvim` 命令來啟動 Neovim，並使用 `:version` 命令來確認其版本，確保安裝成功。

## Vim-plug 安裝

vim-plug 是一個輕量級的插件管理器，它允許你輕鬆地安裝和管理你的 vim/neovim 插件。

### 步驟 1: 下載 Vim-plug

執行以下命令來安裝 vim-plug：

```bash
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
```

這條命令會將 vim-plug 的腳本下載到適當的位置，以便 Neovim 可以加載它。

### 步驟 2: 配置插件

在 `~/.config/nvim/init.vim` 文件中配置你想要安裝的插件。如果你還沒有這個文件，請先創建它。以下是一個配置範例：

```vim
call plug#begin('~/.local/share/nvim/plugged')

" 在這裡列出你想要安裝的插件
Plug 'junegunn/goyo.vim'

call plug#end()
```

### 步驟 3: 安裝插件

啟動 Neovim，執行 `:PlugInstall` 命令來安裝你在 `init.vim` 文件中列出的插件。

## 完成

至此，你已成功在 Ubuntu 上安裝了 Neovim 和 vim-plug。你現在可以開始探索 Neovim 的強大功能，並透過 vim-plug 管理你的插件了。

---

