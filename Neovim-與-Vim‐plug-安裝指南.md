# Ubuntu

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

# Termux 

### 安裝 Neovim

1. **更新軟件包列表**：
   首先，打開 Termux，然後運行以下命令來更新你的軟件包列表，確保你能安裝最新版本的軟件。
   ```sh
   pkg update && pkg upgrade
   ```

2. **安裝 Neovim**：
   使用下面的命令來安裝 Neovim。
   ```sh
   pkg install neovim
   ```

3. **檢查安裝**：
   安裝完成後，你可以通過執行以下命令來檢查 Neovim 是否成功安裝。
   ```sh
   nvim --version
   ```
   如果安裝成功，這條命令將顯示 Neovim 的版本信息。

### 安裝 vim-plug

vim-plug 是一個簡單的插件管理器，用於 Vim 和 Neovim。

1. **下載 vim-plug**：
   使用 curl 下載 vim-plug 到指定目錄。如果你沒有 curl，可以先用 `pkg install curl` 安裝它。
   ```sh
   sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
        https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
   ```

2. **配置 Neovim 以使用 vim-plug**：
   你需要編輯 Neovim 的配置文件 `init.vim`。如果這個文件還不存在，你可以創建它。
   ```sh
   mkdir -p ~/.config/nvim
   touch ~/.config/nvim/init.vim
   ```

   然後使用 Neovim 或任何文本編輯器打開 `init.vim` 文件，並添加以下內容來啟用 vim-plug。
   ```vim
   call plug#begin('~/.local/share/nvim/plugged')
   " 在這裡添加插件
   " 例如: Plug 'junegunn/goyo.vim'
   call plug#end()
   ```

3. **安裝插件**：
   啟動 Neovim，然後執行 `:PlugInstall` 命令安裝你在 `init.vim` 文件中添加的插件。

### 使用 Neovim

現在你已經安裝了 Neovim 和 vim-plug，可以開始探索 Neovim 的功能並使用 vim-plug 來安製各種插件了。

### 注意事項

- Termux 環境中的操作可能會因為 Android 版本或設備不同而有所差異。
- 確保 Termux 應用和其所有軟件包都更新到最新版本以避免兼容性問題。

這份說明文件概述了在 Termux 環境下安裝 Neovim 和 vim-plug 的基本步驟，希望能夠幫助你順利完成安裝和配置。


為了方便使用和參考，我將為你提供一份在 Mac 環境下安裝 Neovim 和 vim-plug 的詳細說明文件。這份文件將指導你通過幾個簡單的步驟完成安裝過程。

---

# Mac

本指南將幫助你在 Mac 上安裝 Neovim 和 Vim-Plug，一個流行的 Vim 插件管理器。

## 安裝 Neovim

### 使用 Homebrew 安裝

1. **打開終端**：找到並啟動 Terminal 應用程序。

2. **安裝 Homebrew**（如果尚未安裝）：在終端中輸入以下命令並執行：

   ```sh
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

3. **使用 Homebrew 安裝 Neovim**：執行以下命令：

   ```sh
   brew install neovim
   ```

4. **確認安裝**：安裝完成後，你可以通過執行 `nvim` 命令來啟動 Neovim，確認安裝成功。

## 安裝 Vim-Plug

Vim-Plug 是一個為 Vim 和 Neovim 設計的輕量級插件管理器。

1. **安裝 Vim-Plug**：在終端中執行以下命令來安裝 Vim-Plug：

   ```sh
   curl -fLo ~/.local/share/nvim/site/autoload/plug.vim --create-dirs \
        https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
   ```

2. **配置 Neovim 以使用 Vim-Plug**：

   - 打開或創建 Neovim 的配置文件 `~/.config/nvim/init.vim`。如果 `.config/nvim` 目錄不存在，請先創建它。
   - 在 `init.vim` 文件中加入以下配置，以開始使用 Vim-Plug：

     ```vim
     call plug#begin('~/.local/share/nvim/plugged')

     " 在這裡加入你想安裝的插件
     " 例如：Plug 'junegunn/goyo.vim'

     call plug#end()
     ```

3. **安裝插件**：啟動 Neovim，運行 `:PlugInstall` 命令來安裝你的插件。

## 結語

恭喜你！此時，你已經成功在 Mac 上安裝了 Neovim 和 Vim-Plug。你現在可以開始探索 Neovim 的強大功能並通過 Vim-Plug 管理你的 Vim 插件了。

---

請按照上述步驟進行操作，如果遇到任何問題，可以查閱相關的官方文檔或尋求社區的幫助。