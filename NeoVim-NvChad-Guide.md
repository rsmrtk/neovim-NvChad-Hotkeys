# 🚀 NeoVim + NvChad: Complete Development Guide
# 🚀 NeoVim + NvChad: Повний Посібник для Розробки

[![NeoVim](https://img.shields.io/badge/NeoVim-0.8+-brightgreen.svg)](https://neovim.io/)
[![NvChad](https://img.shields.io/badge/NvChad-2.5+-blue.svg)](https://nvchad.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> 🌟 **English** | **Українська** - A comprehensive guide to mastering NeoVim with NvChad configuration
> 
> 🌟 **Повний двомовний посібник** для опанування NeoVim з конфігурацією NvChad

## 📚 Table of Contents | Зміст

| English | Українська |
|---------|------------|
| 1. [Introduction](#introduction--вступ) | 1. [Вступ](#introduction--вступ) |
| 2. [Installation](#installation--встановлення) | 2. [Встановлення](#installation--встановлення) |
| 3. [Basic Navigation](#basic-navigation--базова-навігація) | 3. [Базова Навігація](#basic-navigation--базова-навігація) |
| 4. [Operating Modes](#operating-modes--режими-роботи) | 4. [Режими Роботи](#operating-modes--режими-роботи) |
| 5. [Essential Commands](#essential-commands--основні-команди) | 5. [Основні Команди](#essential-commands--основні-команди) |
| 6. [NvChad Configuration](#nvchad-configuration--конфігурація-nvchad) | 6. [Конфігурація NvChad](#nvchad-configuration--конфігурація-nvchad) |
| 7. [Plugins & LSP](#plugins--lsp--плагіни-та-lsp) | 7. [Плагіни та LSP](#plugins--lsp--плагіни-та-lsp) |
| 8. [File Manager](#file-manager--файловий-менеджер) | 8. [Файловий Менеджер](#file-manager--файловий-менеджер) |
| 9. [Search & Replace](#search--replace--пошук-та-заміна) | 9. [Пошук та Заміна](#search--replace--пошук-та-заміна) |
| 10. [Git Integration](#git-integration--інтеграція-git) | 10. [Інтеграція Git](#git-integration--інтеграція-git) |
| 11. [Terminal](#terminal--термінал) | 11. [Термінал](#terminal--термінал) |
| 12. [Language Setup](#language-setup--налаштування-мов) | 12. [Налаштування Мов](#language-setup--налаштування-мов) |
| 13. [Productivity Tips](#productivity-tips--поради-продуктивності) | 13. [Поради Продуктивності](#productivity-tips--поради-продуктивності) |
| 14. [Troubleshooting](#troubleshooting--налагодження) | 14. [Налагодження](#troubleshooting--налагодження) |

---

## 🌟 Introduction | Вступ

### English
NeoVim with NvChad is a powerful development environment that combines the speed of vim with modern IDE capabilities. NvChad provides a ready-made configuration with a beautiful interface and useful plugins, making it perfect for developers who want efficiency without sacrificing functionality.

**Key Benefits:**
- ⚡ Lightning-fast startup and performance
- 🎨 Beautiful, customizable UI
- 🔧 Pre-configured with essential plugins
- 🚀 Modern features like LSP, autocompletion, and syntax highlighting
- 🛠️ Extensible and customizable

### Українська  
NeoVim з NvChad - це потужне середовище розробки, що поєднує швидкість vim з сучасними можливостями IDE. NvChad надає готову конфігурацію з красивим інтерфейсом та корисними плагінами, що робить його ідеальним для розробників, які хочують ефективності без втрати функціональності.

**Ключові переваги:**
- ⚡ Блискавично швидкий запуск і продуктивність
- 🎨 Красивий, налаштовуваний інтерфейс
- 🔧 Попередньо налаштований з необхідними плагінами
- 🚀 Сучасні функції як LSP, автодоповнення та підсвітка синтаксису
- 🛠️ Розширюваний і налаштовуваний

---

## 📦 Installation | Встановлення

### 📋 Prerequisites | Попередні вимоги

#### English
**System Requirements:**
- NeoVim 0.8+ (latest stable recommended)
- Git (for plugin management)
- Node.js & npm (for LSP servers)
- ripgrep (for fast searching)
- fd (for file finding)
- A Nerd Font (for icons)

```bash
# Arch Linux
sudo pacman -S neovim git nodejs npm ripgrep fd

# Ubuntu/Debian
sudo apt install neovim git nodejs npm ripgrep fd-find

# macOS (with Homebrew)
brew install neovim git node ripgrep fd

# Install a Nerd Font (recommended: JetBrains Mono Nerd Font)
# Download from: https://www.nerdfonts.com/font-downloads
```

#### Українська
**Системні вимоги:**
- NeoVim 0.8+ (рекомендується остання стабільна версія)
- Git (для керування плагінами)
- Node.js та npm (для LSP серверів)
- ripgrep (для швидкого пошуку)
- fd (для пошуку файлів)
- Nerd Font (для іконок)

### 🚀 NvChad Installation | Встановлення NvChad

#### English
```bash
# 1. Backup existing Neovim configuration (if any)
mv ~/.config/nvim ~/.config/nvim.backup
mv ~/.local/share/nvim ~/.local/share/nvim.backup
mv ~/.cache/nvim ~/.cache/nvim.backup

# 2. Clone NvChad
git clone https://github.com/NvChad/NvChad ~/.config/nvim --depth 1

# 3. First launch (plugins will install automatically)
nvim
```

**What happens on first launch:**
- 📦 Lazy.nvim plugin manager installs automatically
- 🔌 All essential plugins are downloaded and configured
- 🎨 Default theme and UI elements are set up
- ⏱️ This process takes 2-5 minutes depending on your internet speed

#### Українська
```bash
# 1. Резервна копія існуючої конфігурації Neovim (якщо є)
mv ~/.config/nvim ~/.config/nvim.backup
mv ~/.local/share/nvim ~/.local/share/nvim.backup
mv ~/.cache/nvim ~/.cache/nvim.backup

# 2. Клонування NvChad
git clone https://github.com/NvChad/NvChad ~/.config/nvim --depth 1

# 3. Перший запуск (плагіни встановляться автоматично)
nvim
```

**Що відбувається при першому запуску:**
- 📦 Менеджер плагінів Lazy.nvim встановлюється автоматично
- 🔌 Всі необхідні плагіни завантажуються та налаштовуються
- 🎨 Встановлюється тема за замовчуванням та елементи інтерфейсу
- ⏱️ Цей процес займає 2-5 хвилин залежно від швидкості інтернету

---

## ⚙️ Operating Modes | Режими Роботи

### English
NeoVim has four primary modes, each designed for specific tasks. Understanding these modes is crucial for efficient editing.

| Mode | Purpose | Entry | Visual Indicator |
|------|---------|-------|------------------|
| 🖥️ **Normal** | Navigation & Commands | `Esc` or `Ctrl+[` | Block cursor |
| ✏️ **Insert** | Text Editing | `i`, `a`, `o`, `O`, `s`, `S` | Line cursor |
| 🔍 **Visual** | Text Selection | `v`, `V`, `Ctrl+v` | Highlighted text |
| ⚙️ **Command** | Execute Commands | `:`, `/`, `?` | Command line |

#### Mode Details:

**1. 🖥️ Normal Mode**
- Default mode for navigation and executing commands
- Press `Esc` from any mode to return here
- Most powerful mode - you can navigate, delete, copy, paste, and more

**2. ✏️ Insert Mode**
- For typing and editing text
- Various ways to enter: `i` (before cursor), `a` (after cursor), `o` (new line below)
- Press `Esc` to return to Normal mode

**3. 🔍 Visual Mode**
- For selecting text
- `v` (character selection), `V` (line selection), `Ctrl+v` (block selection)
- Perfect for copy/paste operations

**4. ⚙️ Command Mode**
- For executing vim commands
- `:` (ex commands), `/` (search forward), `?` (search backward)

### Українська
NeoVim має чотири основні режими, кожен з яких призначений для конкретних завдань. Розуміння цих режимів є вирішальним для ефективного редагування.

| Режим | Призначення | Вхід | Індикатор |
|---------|------------|-------|------------------|
| 🖥️ **Звичайний** | Навігація та команди | `Esc` або `Ctrl+[` | Курсор-блок |
| ✏️ **Вставки** | Редагування тексту | `i`, `a`, `o`, `O`, `s`, `S` | Курсор-лінія |
| 🔍 **Візуальний** | Виділення тексту | `v`, `V`, `Ctrl+v` | Підсвічений текст |
| ⚙️ **Команд** | Виконання команд | `:`, `/`, `?` | Командний рядок |

---

## Базова Навігація

### Рух курсору
```
h - ліворуч    l - праворуч
j - вниз       k - вгору

w - наступне слово
b - попереднє слово
e - кінець слова

0 - початок рядка
$ - кінець рядка
^ - перший не пробільний символ

gg - початок файлу
G  - кінець файлу
5G - перейти до рядка 5

Ctrl+f - сторінка вниз
Ctrl+b - сторінка вгору
Ctrl+d - півсторінки вниз
Ctrl+u - półсторінки вгору
```

### Навігація по словах
```
w  - початок наступного слова
e  - кінець поточного слова
b  - початок попереднього слова
W  - початок наступного СЛОВА (розділено пробілами)
E  - кінець поточного СЛОВА
B  - початок попереднього СЛОВА
```

---

## Основні Команди

### Редагування
```
i - вставка перед курсором
a - вставка після курсору
o - новий рядок нижче
O - новий рядок вище
s - видалити символ і перейти до режиму вставки
S - видалити рядок і перейти до режиму вставки

x - видалити символ
dd - видалити рядок
dw - видалити слово
d$ - видалити до кінця рядка

yy - копіювати рядок
yw - копіювати слово
p - вставити після курсору
P - вставити перед курсором

u - відмінити (undo)
Ctrl+r - повторити (redo)

. - повторити останню команду
```

### Пошук та заміна
```
/pattern - пошук вперед
?pattern - пошук назад
n - наступний результат
N - попередній результат

:%s/old/new/g - замінити всі входження в файлі
:s/old/new/g - замінити в поточному рядку
:%s/old/new/gc - замінити з підтвердженням
```

---

## NvChad Конфігурація

### Основні клавіші NvChad
```
<leader> = Space (пробіл)

<leader>th - переключити тему
<leader>ff - знайти файл
<leader>fa - знайти всі файли
<leader>fw - знайти слово
<leader>fb - знайти буфер
<leader>fh - історія файлів
<leader>fo - знайти старі файли

<leader>gt - Git статус
<leader>cm - Git комміти

<leader>pt - переключити NvTree
<leader>e  - фокус на NvTree

Ctrl+n - переключити NvTree
Ctrl+h/j/k/l - навігація між вікнами

Tab - наступний буфер
Shift+Tab - попередній буфер
<leader>x - закрити буфер
```

### Структура конфігурації
```
~/.config/nvim/
├── init.lua           # Головний файл
├── lua/
│   ├── core/
│   │   ├── init.lua
│   │   ├── mappings.lua
│   │   └── options.lua
│   └── custom/        # Ваші налаштування
│       ├── init.lua
│       ├── mappings.lua
│       ├── plugins.lua
│       └── configs/
```

---

## Плагіни та LSP

### Mason (LSP менеджер)
```
:Mason - відкрити Mason інтерфейс
:MasonInstall <server> - встановити LSP сервер
:MasonUninstall <server> - видалити LSP сервер

# Популярні LSP сервери:
- lua-language-server (Lua)
- pyright (Python)  
- typescript-language-server (TypeScript/JavaScript)
- rust-analyzer (Rust)
- gopls (Go)
- clangd (C/C++)
```

### LSP функції
```
gd - перейти до визначення
gr - показати посилання
K  - показати документацію
<leader>ra - перейменувати символ
<leader>ca - дії коду
<leader>f  - форматувати код

]d - наступна діагностика
[d - попередня діагностика
<leader>q - показати діагностику
```

### Treesitter (підсвітка синтаксису)
```
:TSInstall <language> - встановити мову
:TSUpdate - оновити всі мови
:TSUpdateSync - синхронне оновлення
```

---

## Файловий Менеджер (NvimTree)

### Основні команди
```
Ctrl+n - переключити дерево
<leader>e - фокус на дереві

# В NvimTree:
Enter - відкрити файл/папку
o - відкрити файл/папку
Tab - відкрити файл, залишитись в дереві
v - відкрити вертикально
s - відкрити горизонтально
t - відкрити в новій вкладці

a - створити файл/папку
r - перейменувати
d - видалити
x - вирізати
c - копіювати
p - вставити
y - копіювати назву
Y - копіювати шлях

R - оновити дерево
H - показати приховані файли
I - показати git ігноровані файли
```

---

## Telescope (Пошук)

### Команди пошуку
```
<leader>ff - знайти файли
<leader>fa - всі файли (включно з прихованими)
<leader>fw - знайти слово в проекті
<leader>fb - знайти серед буферів
<leader>fh - історія файлів
<leader>fo - старі файли
<leader>fz - поточний буфер fuzzy find
<leader>cm - git комміти
<leader>gt - git статус
<leader>ma - marks (закладки)
<leader>th - теми

# В Telescope:
Ctrl+j/k - навігація
Enter - відкрити
Ctrl+x - відкрити горизонтально
Ctrl+v - відкрити вертикально
Ctrl+t - відкрити в новій вкладці
Ctrl+u/d - прокрутка попереднього перегляду
Ctrl+c або Esc - закрити
```

---

## Git Інтеграція

### Gitsigns
```
]c - наступна зміна
[c - попередня зміна
<leader>hs - stage hunk
<leader>hr - reset hunk
<leader>hS - stage весь буфер
<leader>hu - unstage hunk
<leader>hR - reset весь буфер
<leader>hp - preview hunk
<leader>hb - показати blame рядка
<leader>tb - toggle blame
<leader>hd - diff поточного файлу
<leader>td - toggle deleted
```

### Fugitive (опційно)
```
:Git або :G - git команди
:Git add . - додати всі зміни
:Git commit - створити комміт
:Git push - відправити зміни
:Git pull - отримати зміни
:Git status - статус репозиторію
```

---

## Термінал

### Toggleterm
```
Ctrl+\ - переключити термінал
<leader>h - горизонтальний термінал
<leader>v - вертикальний термінал

# В терміналі:
Ctrl+\ - сховати термінал
Ctrl+h/j/k/l - навігація між вікнами
```

### Встроєний термінал
```
:terminal - відкрити термінал
:split | terminal - горизонтальний розділ
:vsplit | terminal - вертикальний розділ

# В режимі терміналу:
Ctrl+\ Ctrl+n - вийти з режиму терміналу
i або a - повернутися в режим терміналу
```

---

## Налаштування під Мови

### Python
```lua
-- У custom/configs/lspconfig.lua
local on_attach = require("core.utils").on_attach
local capabilities = require("core.utils").capabilities

require("lspconfig").pyright.setup({
  on_attach = on_attach,
  capabilities = capabilities,
  filetypes = {"python"},
})
```

### JavaScript/TypeScript
```lua
require("lspconfig").tsserver.setup({
  on_attach = on_attach,
  capabilities = capabilities,
  filetypes = {"javascript", "javascriptreact", "typescript", "typescriptreact"},
})
```

### Go
```lua
require("lspconfig").gopls.setup({
  on_attach = on_attach,
  capabilities = capabilities,
  cmd = {"gopls"},
  filetypes = {"go", "gomod", "gowork", "gotmpl"},
  settings = {
    gopls = {
      completeUnimported = true,
      usePlaceholders = true,
      analyses = {
        unusedparams = true,
      },
    },
  },
})
```

---

## Поради для Продуктивності

### Налаштування клавіш
```lua
-- У custom/mappings.lua
local M = {}

M.general = {
  n = {
    -- Швидке збереження
    ["<leader>w"] = { ":w<CR>", "Save file" },
    
    -- Швидке виведення з режиму вставки
    ["jk"] = { "<ESC>", "Exit insert mode", opts = { nowait = true } },
    
    -- Навігація по буферах
    ["<S-h>"] = { ":bprevious<CR>", "Previous buffer" },
    ["<S-l>"] = { ":bnext<CR>", "Next buffer" },
    
    -- Розділення вікон
    ["<leader>sv"] = { ":vsplit<CR>", "Split vertically" },
    ["<leader>sh"] = { ":split<CR>", "Split horizontally" },
  },
}

return M
```

### Корисні плагіни
```lua
-- У custom/plugins.lua
local overrides = require("custom.configs.overrides")

return {
  -- Автопари дужок
  {
    "windwp/nvim-autopairs",
    opts = {
      fast_wrap = {},
      disable_filetype = { "TelescopePrompt", "vim" },
    },
  },
  
  -- Коментарі
  {
    "numToStr/Comment.nvim",
    keys = {
      { "gcc", mode = "n", desc = "Comment toggle current line" },
      { "gc", mode = { "n", "o" }, desc = "Comment toggle linewise" },
      { "gc", mode = "x", desc = "Comment toggle linewise (visual)" },
      { "gbc", mode = "n", desc = "Comment toggle current block" },
      { "gb", mode = { "n", "o" }, desc = "Comment toggle blockwise" },
      { "gb", mode = "x", desc = "Comment toggle blockwise (visual)" },
    },
    config = function(_, opts)
      require("Comment").setup(opts)
    end,
  },
  
  -- Wakatime (відстеження часу)
  {
    "wakatime/vim-wakatime",
    lazy = false,
  },
}
```

### Workflow поради
1. **Використовуйте leader клавіші** - призначте часто використовувані команди на `<leader>` комбінації
2. **Вивчайте motion команди** - `ci"`, `ca(`, `dit` та інші значно пришвидшать редагування
3. **Використовуйте marks** - `ma` для встановлення, `'a` для переходу до закладки
4. **Вивчайте macros** - `qa` почати запис, `q` зупинити, `@a` відтворити
5. **Використовуйте jumplist** - `Ctrl+o` та `Ctrl+i` для навігації по історії переходів

---

## Налагодження

### Логи NeoVim
```bash
# Перевірити логи
tail -f ~/.local/share/nvim/log/lsp.log

# Перевірити здоров'я системи
:checkhealth

# Перевірити LSP
:LspInfo
:LspLog
```

### Загальні проблеми

#### LSP не працює
```vim
:LspInfo  " Перевірити статус LSP
:Mason    " Перевірити встановлені сервери
```

#### Плагіни не завантажуються
```vim
:Lazy sync     " Синхронізувати плагіни
:Lazy health   " Перевірити здоров'я
```

#### Шрифти не відображаються
- Встановіть Nerd Font
- Перевірте налаштування терміналу

#### Повільна робота
```vim
:profile start /tmp/nvim-profile.log
:profile func *
:profile file *
" Виконайте дії
:profile pause
:profile dump
```

---

## Корисні Ресурси

- [NvChad Documentation](https://nvchad.github.io/)
- [Neovim Documentation](https://neovim.io/doc/)
- [LSP Configuration](https://github.com/neovim/nvim-lspconfig)
- [Treesitter](https://github.com/nvim-treesitter/nvim-treesitter)
- [Telescope](https://github.com/nvim-telescope/telescope.nvim)

---

## Швидкий Довідник

### Найважливіші комбінації
| Комбінація | Дія |
|------------|-----|
| `Space ff` | Знайти файл |
| `Space fw` | Знайти слово |
| `Space e`  | Файловий менеджер |
| `Ctrl n`   | Переключити дерево файлів |
| `gcc`      | Коментувати рядок |
| `gd`       | Перейти до визначення |
| `K`        | Показати документацію |
| `Space th` | Змінити тему |
| `Ctrl \`   | Термінал |
| `u`        | Відмінити |
| `Ctrl r`   | Повторити |

Ця документація надає всі необхідні знання для ефективної роботи з NeoVim та NvChad. Починайте з базових команд і поступово додавайте нові можливості по мірі їх вивчення.