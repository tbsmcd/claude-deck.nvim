<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.png">
    <img src="docs/images/logo-light.png" alt="claude-deck.nvim" width="418">
  </picture>
</p>

<p align="center"><a href="README.md">English</a> | 日本語</p>

Neovim のターミナルで [Claude Code](https://docs.claude.com/en/docs/claude-code) のセッションを複数並べて動かし、どのセッションが自分を待っているかをひと目で分かるようにするプラグインです。名前の deck は、複数のセッションを並べて見渡す場所という意味です。

- **状態がひと目で分かる**: 各ターミナルの winbar に番号・状態・タスク名を（状態ごとの色で）表示し、ステータスラインに cwd と session id を表示します
- **デスクトップ通知**（既定は off。有効にするには `notify = { enabled = true }`）: セッションが入力待ちになったときや、許可を求めているときに通知します（今見ているターミナルは除く）
- **複数のセッション**: 右や下に分割して増やせます。`:q` で閉じても裏で動き続け、ピッカーから呼び戻せます
- **クラッシュに強い**: ターミナルの一覧をスナップショットファイルに記録し、Neovim が落ちたあとも `:ClaudeDeck restore` でセッションを再開できます
- **好きなディレクトリで開く**: ディレクトリを選んで新しいターミナルを開けます
- **セッションの分岐**: 今のセッションを分岐させた新しいターミナルを開けます（`--resume <id> --fork-session`）
- **ターミナルごとのモデル**: `--model <model>` を付けてターミナルを開けます（`new(where, { model = "haiku" })`、`:ClaudeDeck new --model haiku`）
- **ターミナルごとの権限モード**: `--permission-mode <mode>` を付けてターミナルを開けます（`new(where, { permission_mode = "acceptEdits" })`、`:ClaudeDeck new --permission-mode acceptEdits`、`ct spawn --permission-mode auto`）
- **集中モード**: ターミナルの cwd で「ファイルツリー ｜ エディタ ｜ ターミナル」を並べた新しいタブを開き、閉じると元の画面構成に戻ります
- **コードの場所を Claude に渡す**: キー 1 つで、今のファイルと行（または選択した行の範囲）を Claude の入力欄に挿入します。例: `app/models/user.rb:24-58`
- **セッション間の連携**: ターミナル内の Claude が `ct list`（`ct list --json` も可）/ `ct read <番号>` で他のセッションの様子を確認でき、`ct spawn` で非表示のターミナルに新しいセッションを起動できます（起動のたびにあなたの許可が必要です。`ct orchestrate on` で orchestration を有効にすると省けます）
- **Claude がコードを見せてくれる**: Claude がファイル（`ct open`）やプルリクエストの差分（`ct diff`）を、ターミナルの隣のエディタに開けます

![4 つの Claude Code セッションを並べ、winbar の色で状態を表示している画面](docs/images/terminals.webp)

はじめて使う場合は、[使い方ガイド](docs/guide.ja.md)を読んでください。ターミナルを開くところから、通知や集中モードまで、実際の作業の流れに沿って説明しています。

## 必要なもの

必須:

- Neovim 0.11 以降
- [Claude Code](https://docs.claude.com/en/docs/claude-code)（`claude` が `PATH` にあること）

任意（なくても動きます）:

- [fzf-lua](https://github.com/ibhagwan/fzf-lua): 分割キー付きのピッカー。ない場合は `vim.ui.select` を使います
- [nvim-tree.lua](https://github.com/nvim-tree/nvim-tree.lua): 集中モードのファイルツリー。ない場合は netrw を使います
- [zoxide](https://github.com/ajeetdsouza/zoxide): `pick_dir()` の候補にディレクトリを追加します
- [jq](https://jqlang.org/): `:ClaudeDeck settings` の JSON を整形して表示します
- [GitHub CLI](https://cli.github.com/)（`gh`）: `ct diff` でプルリクエストの差分を取得します。ない場合（またはプルリクエストがない場合）は、未コミットの変更を表示します
- [terminal-notifier](https://github.com/julienXX/terminal-notifier)（macOS。`brew install terminal-notifier`）: クリックするとターミナルアプリに戻れるデスクトップ通知
- それ以外のデスクトップ通知: macOS では `osascript`（標準搭載。最前面のアプリの判定に `lsappinfo` も使います）、Linux では `notify-send`。ターミナル自身の通知（`notify.method = "osc"`）も使えます。`notify.notifier` で独自の通知方法も指定できます

フックスクリプトと `ct` は `nvim --server` を呼ぶ POSIX `sh` スクリプトです。Claude Code から見える `PATH` に `nvim` が必要です。

## インストール

[lazy.nvim](https://github.com/folke/lazy.nvim) の場合:

```lua
{
    "tbsmcd/claude-deck.nvim",
    cmd = "ClaudeDeck",
    -- 任意: ピッカー用の fzf-lua、集中モードのツリー用の nvim-tree.lua
    -- 一緒にインストールする場合はコメントを外す:
    -- dependencies = { "ibhagwan/fzf-lua", "nvim-tree/nvim-tree.lua" },
    opts = {},
    keys = {
        { "<leader>cc", function() require("claude-deck").toggle() end, desc = "Claude: 開く / 移動 / 追加" },
        { "<leader>cv", function() require("claude-deck").new("right") end, desc = "Claude: 右に新規" },
        { "<leader>cs", function() require("claude-deck").new("below") end, desc = "Claude: 下に新規" },
        { "<leader>cl", function() require("claude-deck").list() end, desc = "Claude: 一覧" },
        { "<leader>cd", function() require("claude-deck").pick_dir() end, desc = "Claude: ディレクトリを選んで新規" },
        { "<leader>cf", function() require("claude-deck").fork() end, desc = "Claude: セッションを分岐" },
        { "<leader>cr", function() require("claude-deck").rename() end, desc = "Claude: タスク名を変更" },
        { "<leader>co", function() require("claude-deck").focus() end, desc = "Claude: 集中モード" },
        { "<leader>cR", function() require("claude-deck").redraw() end, desc = "Claude: 表示を描き直す" },
        { "<leader>cp", function() require("claude-deck").send_location() end, mode = { "n", "x" }, desc = "Claude: ファイルの場所を渡す" },
    },
}
```

キーマップはプラグイン側では設定しません（`send_location()` は、`keys` の代わりに `keymaps.send_location` オプションで割り当てることもできます）。

オプションは `opts` に書きます（[設定](#設定)を参照）。例:

```lua
opts = {
    dir_roots = { "~/src" },
    labels = { waiting = "入力待ち", attention = "確認待ち" },
},
```

## 使い方

| Lua API | コマンド | 説明 |
| --- | --- | --- |
| `toggle()` | `:ClaudeDeck` | ターミナルの外では、表示中のターミナルへ移動するか、新しく開きます。ターミナルの中では右に追加します |
| `new(where?, opts?)` | `:ClaudeDeck new [right\|below] [--model <model>] [--orchestrate] [--permission-mode <mode>]` | 今の window を分割して新しいターミナルを開きます。`opts.model` で Claude Code のモデル（`--model`。`haiku` などの別名か完全な ID）を指定できます。`opts.orchestration`（`--orchestrate`）を指定すると、このターミナルでは `ct spawn` / `ct send` を確認なしで実行できます（既定は `cli.allow_orchestration`）。`opts.permission_mode`（`--permission-mode`）には `default`・`acceptEdits`・`plan`・`auto`・`bypassPermissions` のいずれかを指定できます。省くと Claude Code 自身の既定が使われます。`bypassPermissions` はそのターミナルの権限確認をすべて無効にするため、サンドボックスの中でだけ使ってください |
| `list(opts?)` | `:ClaudeDeck list` | ターミナルを選んで表示します（非表示のものも含む） |
| `pick_dir(opts?)` | `:ClaudeDeck dir` | ディレクトリを選んで新しいターミナルを開きます |
| `fork(where?, opts?)` | `:ClaudeDeck fork [right\|below] [--model <model>] [--orchestrate] [--permission-mode <mode>]` | 今のセッションを分岐させた新しいターミナルを開きます。`opts.model` / `opts.permission_mode` / `opts.orchestration` を省くと、今のターミナルのモデル・権限モード・orchestration の設定を引き継ぎます |
| `set_orchestration(id, enabled)` | `:ClaudeDeck orchestrate on\|off` | ターミナル `id`（nil なら今のターミナル、または集中モードのタブのターミナル）で、`ct spawn` / `ct send` を確認なしで実行できるかどうかを切り替えます。`ct` の節を参照してください |
| `rename()` | `:ClaudeDeck rename` | 今のタスク名を変更します |
| `redraw()` | `:ClaudeDeck redraw` | 同じセッションを開き直して、今のターミナルを今の幅で描き直します |
| `equal()` | `:ClaudeDeck equal` | 今のタブのターミナルの幅（横に並んでいる場合）または高さ（縦に積んでいる場合）をそろえます。ほかの window は変更しません |
| `restore(opts?)` | `:ClaudeDeck restore [file]` | 以前の Neovim のスナップショットに記録されたセッションを再開します（[スナップショットと復元](#スナップショットと復元)）。`opts.file`: スナップショットファイル（ピッカーを使いません）、`opts.latest`: 最新のもの、`opts.list`: 復元後にターミナルのピッカーを開く（スナップショットのピッカーから復元したときは常に開きます） |
| `show_settings()` | `:ClaudeDeck settings` | Claude Code に渡す設定の JSON（hook と権限）を表示します |
| `focus()` | `:ClaudeDeck focus` | 集中モードを切り替えます |
| `send_location()` | `:ClaudeDeck location` | 今のファイルのパスと行（または選択した行の範囲）を Claude の入力欄に挿入します |
| `open_file(path, line?, id?)` | `:ClaudeDeck open <path>[:line]` | ターミナルの集中モードのエディタでファイルを開きます（[`ct open`](#claude-用の-ct-コマンド) を参照） |
| `open_diff(opts?)` | `:ClaudeDeck diff [<パス>[:行]] [--pr <pr>] [--base <ref>]` | プルリクエストの差分（または未コミットの変更）をそこに開きます（[`ct diff`](#claude-用の-ct-コマンド) を参照） |
| `spawn(opts)` | | 画面を変えずに、非表示のターミナルに新しいセッションを起動し、その番号を返します。`opts`: `prompt`（`resume` があれば省略可）、`resume`（続けるセッション ID）、`cwd`、`model`、`permission_mode`（既定: `cli.spawn_permission_mode`）、`title`、`show`、`orchestration`（[`ct spawn`](#claude-用の-ct-コマンド) を参照） |
| `send(id, prompt)` | | idle または waiting のターミナルに作業を打ち込み、リクエスト番号を返します（[`ct send`](#claude-用の-ct-コマンド) を参照） |
| `show(id, where?)` | `:ClaudeDeck show <番号>` | 番号を指定してターミナルを表示します |

`where` を指定しない場合、新しいターミナルは次の場所に開きます。

- ターミナルの中にいるとき: 右に分割
- 空の無名バッファにいるとき（Neovim の起動直後など）: その場で開く（window が 1 つなら全画面）
- それ以外: 右端（エディタの幅の `width_ratio` の割合）

fzf-lua のピッカーでは、`enter` で上のルールどおりに開き、`ctrl-v` で右に、`ctrl-s` で下に分割して開きます。ディレクトリのピッカーでは、さらに `tab` で選んだディレクトリの中に入り、`shift-tab` で 1 つ上に戻れます。

`pick_dir()` の候補は、今のディレクトリ、その直下のディレクトリ、各ターミナルの cwd、`dir_roots` の直下のディレクトリ、zoxide のディレクトリの順に並びます。「直下のディレクトリ」として並べるものからは隠しディレクトリ（`.` で始まる名前）を除きますが、ターミナルの cwd と zoxide のディレクトリからは除きません。fzf-lua では、ここからディレクトリをたどれます。`tab` を押すと、選んだディレクトリ自身（そこで開く用）とその直下のディレクトリの一覧に切り替わり、`shift-tab` を押すと、親ディレクトリについて同じ一覧を表示します（最初の一覧では今のディレクトリの親）。絞り込みで何も一致しないときに `tab` を押すと、同じ一覧を表示し直します。`vim.ui.select` では最初の一覧だけを表示します。

![fzf-lua でのターミナル一覧](docs/images/ja/list.webp)

#### 集中モード

`focus()` を実行すると、ターミナルの cwd で「ファイルツリー ｜ エディタ ｜ ターミナル」を並べた新しいタブを開きます。そのタブでもう一度実行すると、元の画面構成に戻ります。

![集中モード: ファイルツリー、エディタ、ターミナル](docs/images/ja/focus.webp)

#### ファイルと行を Claude に渡す

[集中モード](#集中モード)で使う機能です。エディタとターミナルを並べた状態で、エディタ側で `send_location()`（`:ClaudeDeck location`）を実行すると、読んでいるコードの場所を Claude に伝えられます（集中モード以外でも、そのタブに表示しているターミナルが 1 つだけなら使えます。`ct diff` の差分のバッファでも使え、カーソル位置のファイルと行を送ります）。ファイルのパスと行を Claude の入力欄に挿入してターミナルへ移動するので、そのまま続けて指示を入力できます。

- ノーマルモード: カーソルのある行。例: `app/services/example.rb:24`
- ビジュアルモード（`v`、`V`、`CTRL-V`）: 選択した行の範囲。例: `app/services/example.rb:24-58`

パスはターミナルの cwd からの相対パスです（cwd の外にあるファイルは絶対パスで、ホームディレクトリの下なら `~` で始まります）。末尾には空白を 1 つ付けます。パスに空白が含まれていても、エスケープせずにそのまま挿入します。送信はしません（Enter は送りません）。保存していない変更があっても、渡すのはパスと行番号だけです。挿入先は、集中モードのタブではその集中モードのターミナルです。集中モード以外のタブでは、そのタブに表示しているターミナルがちょうど 1 つのときに、そのターミナルへ挿入します。それ以外の場合や、ファイル以外のバッファ（名前のないバッファやターミナルの中）で実行した場合、挿入先のターミナルが終了していたりタブに表示されていなかったりする場合は、何も挿入せず、理由をメッセージで表示します。

キーは、[インストール](#インストール)の例のように、ノーマルモードとビジュアルモードの両方（`mode = { "n", "x" }`）に割り当ててください。`keymaps.send_location = "<leader>cp"` を設定すると、`setup()` がこのキーマップを作ります。

ターミナルの window を `:q` で閉じても、非表示になるだけです。Claude のセッションは動き続け、状態の更新や通知も続きます。`list()`（`:ClaudeDeck list`）で呼び戻せます。終了するには Claude で `/exit` を実行してください。

ターミナルが最後の 1 枚の window でも同じです。`:q`（`ZZ`、`<C-w>q`、`:x` も同様）で Neovim は終了せず、空の window が残ります。裏で動いているターミナルの数はメッセージで表示されます。Neovim を終了するには `:qa` を使ってください。空の window でもう一度 `:q` すると Neovim が終了し、Claude のセッションもすべて終了します。この挙動は `keep_alive_on_quit` で切り替えられます。

### ウィンドウの操作

ターミナルの中で押したキーは Claude に送られます。ウィンドウを操作するときは、先にターミナルモードから抜けてください。

| キー | 動作 |
| --- | --- |
| `<C-q>` | ターミナルモードを抜ける（claude-deck のターミナルだけ。`keymaps.normal_mode`） |
| `<C-\><C-n>` | ターミナルモードを抜ける（Neovim 標準） |
| `<C-]>` | Claude に `<Esc>` を送る（claude-deck のターミナルだけ。`keymaps.send_esc`）。2 回押すと `Esc Esc` になる |
| `<C-w>h` / `<C-w>j` / `<C-w>k` / `<C-w>l` | 別の window へ移動（ノーマルモード） |
| `<C-w><` / `<C-w>>` / `<C-w>-` / `<C-w>+` | サイズを変更（ノーマルモード。`10<C-w>>` のように回数も指定可） |
| `<C-w>=` | window の大きさをそろえる |
| 境界線をマウスでドラッグ | サイズを変更 |

ターミナルの window に戻ると、自動でターミナルモードになります（`auto_insert`）。

ターミナルモードのまま window を操作したい場合は、`keymaps.window = "<C-w>"` を設定してください。その代わり、Claude Code の `Ctrl+W`（単語の削除）は使えなくなります。

エディタやファイルツリーの幅を変えずにターミナルだけを同じ幅に戻すには、`equal()`（`:ClaudeDeck equal`）を実行します。`'winfixwidth'` が設定された window は変更しません。

`'equalalways'` が有効でも、ターミナルを開いたときに他の window の大きさは変わりません。分割はターミナルの領域の中で行います。

#### 参考: ターミナルモードから `<Esc>` と `<C-h/j/k/l>` を使う設定

作者は次のようなグローバルなキーマップを使い、`<Esc>` でターミナルモードを抜け、`<C-h/j/k/l>` でどのモードからでも window を移動しています。参考までに載せます。

```lua
-- <Esc> でターミナルモードを抜ける（Claude への <Esc> は <C-]> で送る）
vim.keymap.set("t", "<Esc>", [[<C-\><C-n>]])

-- ノーマルモードとターミナルモードで <C-h/j/k/l> で window を移動する
for _, key in ipairs({ "h", "j", "k", "l" }) do
    vim.keymap.set("n", "<C-" .. key .. ">", "<C-w>" .. key)
    vim.keymap.set("t", "<C-" .. key .. ">", [[<C-\><C-n><C-w>]] .. key)
end
```

この設定にすると、次のキーは Claude Code に届かなくなります: `Esc`（中断。`Esc Esc` で巻き戻し）、`Ctrl+K`（行末まで削除）、`Ctrl+L`（再描画）、`Ctrl+H`（多くのターミナルでは Backspace）。また、claude-deck 以外のすべてのターミナルにも適用されます。

> [!NOTE]
> Neovim のターミナルは `<Esc>` を Claude に送ります（中断）。ターミナルモードの `<Esc>` を自分でノーマルモードへの移行に割り当てている場合は、`<C-]>` で Claude に `<Esc>` を送れます（2 回押すと `Esc Esc`）。

### 会話をさかのぼる

Claude Code には 2 つの表示方式があり、claude-deck は既定で従来の表示（classic）で起動します（`renderer`）。

**classic（既定）**: 会話はすべてターミナルのバッファに残ります。ターミナルモードを抜けて（`<C-q>`）、いつもの Neovim の操作が使えます。`j` / `k`、`<C-u>` / `<C-d>`、`gg` / `G` で移動、`/` で検索、`v` と `y` でコピー。`i` で入力に戻ります。

**fullscreen**: 会話の履歴は Claude Code が持ち、バッファには今の画面の分しか残りません。Claude Code の中でスクロールします。`PageUp` / `PageDown`（Mac では `Fn+↑` / `Fn+↓`）、`Ctrl+End` で最新へ、`Ctrl+O` の transcript 表示（`j` / `k` で移動、`/` で検索）、またはマウスホイール。

| | classic | fullscreen |
| --- | --- | --- |
| ちらつき | 出力中にちらつくことがある | ちらつかない |
| 入力欄の位置 | 会話の末尾に続く。会話が window に収まる間は上のほうにあり、あふれてからは下に落ち着く | 常に画面の下 |
| 履歴の場所 | ターミナルのバッファ（最大 `scrollback` 行） | Claude Code が持つ。バッファには 1 画面分だけ |
| スクロール・検索・コピー | Neovim のノーマルモード（`j` / `k`、`/`、`y`） | `PageUp` / `PageDown`、`Ctrl+O` の transcript、マウスホイール |
| マウスのクリック | Neovim が受け取る | Claude Code が受け取る |
| 長い会話 | 描き直しの跡が、重複した行としてスクロールバックに残ることがある | 見えている部分だけを描くので重くならない |
| window の大きさの変更 | 古い出力の断片が残ることがある | 全体が描き直される |

フルスクリーン表示にする場合や、Claude Code 側の設定（`tui`）に任せる場合は、次のように設定します。

```lua
require("claude-deck").setup({ renderer = "fullscreen" }) -- または renderer = false
```

`renderer = false` のときは、環境変数を変更しません。Neovim の環境に `CLAUDE_CODE_NO_FLICKER` があればそれが使われ、なければ Claude Code の `tui` の設定に従います。

表示方式は環境変数 `CLAUDE_CODE_NO_FLICKER`（classic は `0`、fullscreen は `1`）で Claude に渡します。この環境変数は `tui` の設定より優先されます。変更は、そのあとに開いたターミナルから反映されます。

### スナップショットと復元

ターミナルの一覧は Neovim のメモリ上にしかないため、クラッシュすると失われます。そこで claude-deck は、ターミナルの追加・削除や、状態・タイトル・session id・モデル・権限モード・orchestration の変更のたびに、スナップショットを `vim.fn.stdpath("state") .. "/claude-deck/<起動時刻>-<pid>.json"`（Neovim ごとに 1 ファイル）に書きます。書き込みはデバウンスされ（500 ms に 1 回まで）、アトミックに行われます。正常に終了したときは、ファイルに `"clean_exit": true` が付きます。ターミナルごとに記録するのは `id`・`cwd`・`title`・`title_source`・`state`・`session_id`・`model`・`permission_mode`・`orchestration`・`spawned_by`・`resumed_from` です。

Claude Code の会話そのものは、クラッシュしても Claude Code 自身の transcript に残っています。`:ClaudeDeck restore` は、ほかの Neovim のスナップショットを新しい順に（日時・pid・ターミナル数・cwd つきで）一覧にして選ばせます。選んだスナップショットのうち、終了しておらず session id があるターミナルを、`--resume <session id>` で、同じ cwd・モデル・権限モード・orchestration・タイトルのまま、非表示のターミナルとして再開します（`resumed_from` には元の session id が入り、`spawned_by` は復元した親に付け替えます。親を復元しなかった場合は空になります）。まだ会話を始めていないターミナル（session id なし）と、ディレクトリがなくなったターミナルはスキップされ、メッセージに件数が出ます。復元したターミナルは `New` で戻り、状態はこれまでどおりフックから更新されます。続けてターミナルの一覧が開くので、表示したいものを選べます。`:ClaudeDeck restore <file>` ならピッカーを使わず、`require("claude-deck").restore({ latest = true })` なら最新のスナップショットを使います。

ファイルは `snapshot` オプションで制御します。`enabled = false` で書き込みを止めます（restore は既存のファイルを読めます）。`keep` は残すファイルの総数（古いものから削除）、`keep_days` は、ほかの Neovim のファイルを削除するまでの日数です。`0` は無制限を意味します。実行中の Neovim のファイルは削除されません。

### 状態

| 状態 | 意味 | きっかけ | 通知 |
| --- | --- | --- | --- |
| New | 起動した直後で、まだプロンプトを送っていない | 起動 / `SessionStart` | |
| Running | Claude が作業している | `UserPromptSubmit`, `PostToolUse` | |
| Waiting | Claude が応答を終え、次のプロンプトを待っている | `Stop` | あり |
| Needs you | 作業の途中で、あなたの回答（許可の確認や質問への返答）を待って止まっている | `Notification` | あり |
| Exited | Claude のプロセスが終了した | プロセスの終了 | |

通知は `notify.enabled = true` のときだけ送られます（既定は off）。

「Waiting」は、Claude が実行の順番を待っているという意味ではありません。あなたがプロンプトを送るまで、何も進みません。

既定では（`cli.enabled`、`cli.system_prompt`、`cli.auto_title` がすべて有効なとき）、タスク名は Claude がタスクを把握した時点で `ct title` で付けます（[後述](#claude-用の-ct-コマンド)）。それまでは最初のプロンプトの先頭部分を使います（スラッシュコマンドは使いません）。`rename()` で自分で付けた名前が優先され、頼まない限り Claude は変更しません。`/clear` するとタスク名はリセットされますが、`rename()` で付けた名前は残ります。

各ターミナルの表示は 2 行です。

```
 #4 Needs you │ 確認してからマイグレーションを実行   ← winbar
 ~/src/app                      session 317dbc5c   ← ステータスライン
```

`statusline = false` にした場合や、`'laststatus'` が 3（全体で 1 本のステータスライン）の場合は、cwd を winbar の右側に表示します。window が狭いときは、cwd を短縮形にするか省きます。ターミナルのバッファ名は `claude:#<番号> <タスク名>` になるので、タブラインや他のステータスラインでも読みやすく表示されます。

`ct spawn` で起動したターミナルでは、winbar に自分の番号の前に親の番号を表示します（`#6›#8 Running │ …`）。終了していない子ターミナルがある場合は、状態の後ろにその数を表示します（`#6 Waiting ·2 │ …`）。`list()` と `ct list` では、子ターミナルを親の直下に `  └ ` を付けて表示します。

状態名は `labels` で変更できます（[設定](#設定)を参照）。

### 通知

通知は既定で off です。有効にするには、`setup()` で `notify = { enabled = true }` を指定します。

通知は少し遅らせて（`notify.delay`、既定は 2 秒）送ります。その間に Claude が動き出した場合は、通知を送りません。バックグラウンドの処理を待つために Claude がいったん応答を終え、処理が終わると自動で再開する場合に備えたものです。

次の条件をすべて満たすときだけ、通知を出しません。

1. Neovim にフォーカスがある（`FocusGained` / `FocusLost`）
2. 今の window にそのターミナルが表示されている
3. macOS の場合、Neovim を動かしているターミナルアプリが最前面にある（フォーカスの変化を伝えないターミナルへの対策として `lsappinfo` で確認します）

通知の出し方は `notify.method` で選べます（`notify.notifier` を設定した場合はそちらが優先されます）。

| 方法 | 説明 |
| --- | --- |
| `"auto"`（既定） | macOS では `terminal-notifier` があれば `"terminal-notifier"`、なければ `"osascript"`。Linux では `"notify-send"` |
| `"terminal-notifier"` | macOS。通知をクリックすると、Neovim を動かしているターミナルアプリに戻れます。同じターミナルの通知は新しいもので置き換えます |
| `"osc"` | ターミナルエミュレータ自身が通知を出します（OSC 9 のエスケープシーケンス。iTerm2 などが対応しています）。クリックするとターミナルに戻れます。ターミナル側で通知を許可しておく必要があります（iTerm2 では Profiles > Terminal > Notifications）。GUI や `--headless` では何もしません。tmux の中では、OSC 9 が外側のターミナルに届きません |
| `"osascript"` | macOS 標準。通知をクリックしてもターミナルアプリには**戻れません** |
| `"notify-send"` | Linux |

macOS では、通知のクリックで Neovim に戻れるよう terminal-notifier を入れておくことをおすすめします（`brew install terminal-notifier`）。入っていれば `"auto"` で使われます。指定した方法のコマンドが見つからない場合は、`setup()` で一度だけ警告し、`"auto"` を使います。実際に使われる方法と、クリックでターミナルに戻れるかどうかは `:checkhealth claude-deck` で確認できます。

macOS で terminal-notifier の通知が表示されないときは、システム設定の「通知」で terminal-notifier を許可してください（初回は許可の確認が表示されないことがあります）。通知コマンドが失敗した場合は、Neovim に理由を示す警告が表示されます（コマンドごとに、セッション中一度だけ）。

### Claude 用の `ct` コマンド

ターミナルの中では `ct` が `PATH` に入っており、`--append-system-prompt` でそのことを Claude に伝えています。

```sh
ct list            # 全ターミナルの番号・状態・タスク名・cwd・session_id・transcript のパス・モデル
ct list --json     # 同じ内容を 1 つの JSON オブジェクトで
ct read 2 [件数]   # ターミナル #2 の直近の会話（既定 20 件）
ct title "ログイン不具合の修正"   # このターミナルのタスク名を付ける（名前なしなら今の名前を表示）
ct title --force "…"              # rename() で付けた名前も置き換える
ct open app/greeter.rb:24         # 集中モードのエディタでファイルを開く（行の指定もできる）
ct diff                           # プルリクエストの差分（または未コミットの変更）をそこに開く
ct diff app/greeter.rb:24         # … そのファイル（と行）の位置にカーソルを置いて
ct diff --pr 5559 app/greeter.rb:24  # 別のプルリクエストの差分
ct spawn --title "ログイン修正" --prompt-file task.md  # 非表示のターミナルに新しいセッションを起動する
ct send 3 --prompt-file task.md  # idle または waiting のターミナル #3 に作業を渡す
ct wait 3 4 --timeout 300  # #3 と #4 に渡した作業が終わるまで待つ
ct orchestrate on          # このターミナルで ct spawn / ct send を確認なしで実行できるようにする
```

`ct spawn`・`ct send`・`ct orchestrate` 以外は、許可の確認なしで実行できます（`ct spawn` / `ct send` は orchestration が有効なら確認なしです。後述）。たとえば「#1 でやっている作業と矛盾しないか確認して」のように頼めます。

`cli.auto_title`（既定で有効）のときは、タスクを把握したらすぐに `ct title` でターミナルに名前を付け、タスクが変わったら付け直すよう Claude に伝えます。名前は、プロンプトと同じ言語の短いものにするよう指示しています。名前の上限は表示幅で 40 桁（日本語は 1 文字 2 桁）です。超えた名前は切り詰めずに拒否し、Claude に短くさせます。`rename()` で自分で付けた名前が優先され、`ct title` では変更できません。Claude が `ct title --force` を使うのは、名前を変えるよう頼んだときだけです。

`ct open <パス>[:行]` は、そのターミナルの[集中モード](#集中モード)のエディタのウィンドウでファイルを開き、そのウィンドウに（ノーマルモードで）移動します。行を指定するとその行にカーソルを置きます（行数を超えるときは最終行。`パス:行:桁` は行だけを使います）。そのターミナルの集中モードがなければ、先に集中モードを開きます（ターミナルが隠れていれば表示します）。相対パスは Claude のシェルの今のディレクトリからの相対で、`~/` や絶対パスも使えます。`foo:24` のような名前のファイルがあれば、そのファイルを開きます。ディレクトリは開けません。スワップファイルがある場合は読み取り専用で開きます。ファイルを開いて・見せてと頼まれたときや、説明している箇所を見せたいときに使うよう Claude に伝えているので、「app/index.html を開いて」「greeter.rb の 24 行目を開いて」のように頼めます。Neovim からは `open_file(path, line?, id?)` と `:ClaudeDeck open <パス>[:行]` で同じことができます（対象は今のターミナル、または集中モードのタブならそのターミナル）。相対パスの基準は、`open_file()` ではターミナルの cwd、`:ClaudeDeck open` では Neovim の今のディレクトリです。

`ct diff [<パス>[:行]] [--pr <pr>] [--base <ref>]` は、同じエディタのウィンドウに差分を読み取り専用のバッファ（filetype は `diff`）で開きます。内容は、今のブランチのプルリクエストの差分（`gh pr diff`。[GitHub CLI](https://cli.github.com/) とプルリクエストが必要）、それがなければ未コミットの変更（`git diff HEAD`）です。`--pr <pr>`（番号・URL・ブランチ）を付けると、今のブランチのものではなくそのプルリクエストを表示します（checkout せずにレビューしているときなど）。`--base <ref>` を付けると、プルリクエストは探さず、作業ツリーとその ref を比較します（`git diff <ref>`）。バッファの 1 行目に差分の出どころを表示します。パスを指定するとそのファイルの箇所に、行も指定すると新しい側のその行にカーソルを置きます（どのハンクにもない行なら、いちばん近いハンクの見出し）。変更のないファイルは拒否します。差分のバッファでは、`<CR>` でカーソル位置のファイルをその行で差分の右のウィンドウに開き（差分はそのまま残ります。差分を表示中の `ct open` も同じくその隣にファイルを開きます）、`]f` / `[f` でファイル間、`]c` / `[c` でハンク間を移動し、`q` でウィンドウを閉じます。そこで `send_location()` を使うと、カーソル位置のファイルと行を送ります。差分・変更・プルリクエストを見せてと頼まれたときや、説明している変更を見せたいときに使うよう Claude に伝えているので、「この PR の差分を見せて」「greeter.rb の変更を見せて」のように頼めます。Neovim からは `open_diff({ path?, line?, pr?, base?, id? })` と `:ClaudeDeck diff [<パス>[:行]] [--pr <pr>] [--base <ref>]` で同じことができます（相対パスの基準は、それぞれターミナルの cwd と Neovim の今のディレクトリ）。

`ct list --json` は、`{"self": <番号または null>, "terminals": [ … ]}` という 1 つの JSON オブジェクトを出力します。ターミナルごとに 1 件、番号順に並び、`id`、`state`（設定で変えられる表示名ではなく内部名: `idle`・`running`・`waiting`・`attention`・`exited`）、`title`、`title_source`（`"claude"`・`"user"`・`"auto"`、または null）、`cwd`、`session_id`、`transcript_path`、`model`、`permission_mode`、`spawned_by`、`resumed_from`（`ct spawn --resume` に渡したセッション ID。なければ null）、`orchestration`（true または false）、`usage` を持ちます（不明な値は null。`orchestration` を除く）。`model` はターミナルの起動時に要求したモデル（`--model`）で、Claude Code が実際に使うモデルとは限りません。`permission_mode` は `--permission-mode` で要求したモードです（指定がなければ null）。`usage` は、まだ読める transcript がない場合（または `cli.usage` が false の場合）は null で、そうでなければ `{"model", "turns", "input_tokens", "output_tokens", "cache_read_input_tokens", "cache_creation_input_tokens", "context_tokens"}` です。transcript の assistant の行を集計したもので（サブエージェントの行とデコードできない行は除きます）、`usage.model` は最新のターンについて transcript が報告するモデル（要求した `model` と違い、実際に使われたモデル）、`turns` は assistant のターン数、4 つのトークン数は全ターンの合計、`context_tokens`（最新のターンの `input_tokens + cache_read_input_tokens + cache_creation_input_tokens`）は現在のコンテキストの大きさの目安です。これらは transcript に記録された数値であり、請求額ではありません。transcript の形式は Claude Code の内部仕様で、変わる可能性があります。読むのは毎回ファイルの追記された部分だけです。`ct list` には同じ内容が `usage:` の 1 行で表示され、ターミナル window のステータスラインにはコンテキストの大きさ（例: `120k ctx`）が表示されます。

`ct spawn [--title <名前>] [--cwd <ディレクトリ>] [--model <model>] [--permission-mode <mode>] (--prompt <テキスト> | --prompt-file <パス>) [--resume <セッション ID>] [--show]` は、新しいターミナルに Claude Code のセッションを起動し、`{"id": 4, "cwd": "…", "model": null, "permission_mode": null, "title": "…"}` を 1 行で出力します。プロンプトは `--prompt` と `--prompt-file` のどちらか一方だけを指定します（ファイルは Neovim が読み込み、相対パスは Claude のシェルのカレントディレクトリからの相対です）。プロンプトは入力欄に打ち込まれるのではなく、Claude Code の最初の引数として（`--` の後に）渡され、そのターミナルの最初のリクエストとして登録されます（`ct send` を参照）。そのため `ct wait` で追跡できます。`--resume <セッション ID>`（`ct list --json` の `session_id`。以前の Neovim で作ったセッションでも構いません）を付けると、そのセッションを新しいターミナルで続けます。このときプロンプトは省略でき、省くと worker は `idle` のまま起動し、リクエストは作られません。出力にも `"resumed_from": "<ID>"` が加わります。`--cwd` を省くと呼び出し元のターミナルの cwd になり、存在するディレクトリでなければなりません。名前の規則は `ct title` と同じです（40 セルまで）。ターミナルは非表示で作られ、今のタブ・window・カーソル・モードは変わりません。ほかの非表示のターミナルと同じく、`show()` や `list()` で表示できます。`--show` を付けると、代わりに呼び出し元のターミナルの右（呼び出し元がこのタブに表示されていないときはタブの右端。ほかの window の大きさが変わることがあります）に開き、フォーカスは元の場所に残ります。Claude Code を起動できないとき（たとえば `claude` が PATH にない）は、何も残さずエラーを出力します。起動できる、終了していない `ct spawn` のターミナルは `cli.spawn_limit`（3）個までです。ほかの `ct` コマンドと違い、`ct spawn` は事前に許可されていません。そのターミナルで orchestration が有効（`ct orchestrate` を参照）な場合を除き、そのつど Claude Code があなたに許可を求め、Claude には、他のセッションに作業を任せるよう頼まれたときだけ使うよう伝えています。`--permission-mode`（`default`・`acceptEdits`・`plan`・`auto`・`bypassPermissions`）で worker の権限モードを指定します。省くと `cli.spawn_permission_mode` が使われ、それも未設定なら何も渡さないので Claude Code 自身の既定になり、worker は権限の確認のたびに止まります（状態は `attention`）。親はこれに答えられません。`acceptEdits`（または `auto`）なら、worker はそうした確認で止まらずに進められます。どのモードを使うかはあなたが決めることで、Claude には、あなたの指示に従い、`bypassPermissions` を自分では選ばないよう伝えています。`bypassPermissions` はその worker の権限確認をすべて無効にするため、サンドボックスの中でだけ使ってください。Neovim からは `spawn({ prompt, resume?, cwd?, model?, permission_mode?, title?, show?, orchestration? })` で同じことができ、新しい番号を返します（失敗したときは nil とメッセージ）。

`ct send <番号> (--prompt <テキスト> | --prompt-file <パス>)` は、`idle` または `waiting` の既存のターミナル（呼び出し元自身は不可）に作業を渡し、`{"id": 3, "request": "r1"}` を 1 行で出力します。プロンプトはどちらか一方だけを指定し（`--prompt-file` の相対パスは Claude のシェルからの相対です）、対象の入力欄に 1 回のブラケットペーストとして打ち込まれるので、複数行でも 1 つのメッセージになります。その少し後に改行（キャリッジリターン）で送信されます。対象が running・attention・exited のターミナルのとき、存在しないとき、プロセスが生きていないとき、起動中のとき（`ct: terminal #3 is still starting`: まだ `SessionStart` が届いていない）、Claude Code がまだ受け付けていないリクエストが残っているとき（`ct: terminal #3 has a pending request r2 (not received yet)`。2 つのペーストが 1 つの入力欄に入らないようにするため）、プロンプトが未指定・空・読めない・NUL バイトを含むときは拒否されます（`ct: …`、終了コード 1）。成功は入力を書き込んだことを意味するだけで、Claude が受け付けたことまでは保証しません。送るたびにリクエスト番号（`r1`、`r2`、…）が付き、対象に記録されます。Claude Code が、同じテキスト、またはそれを含むテキスト（入力欄に下書きがあった場合）のプロンプトの送信を通知（hook の `UserPromptSubmit`）すると受信済みになります。比較では CRLF を LF とみなし、Claude Code が長いペーストの前後に付ける `<pasted_content …>` タグは無視します。次の `Stop`（またはターミナルの終了）で完了になります。リクエストが未受信のまま `Stop` が届いたときは、そのターンはリクエストなしで終わったので `lost` になり、再び送れるようになります。`ct list --json` には最新のものが `"last_request": {"id", "from", "received", "completed", "lost", "sent_at"}` として載ります（送っていなければ null）。**プロンプトは短くしてください。** Claude Code は長いペーストを貼り付けられた内容として扱い、作業者はそれをあなたの指示ではなくデータとして重く見ないことがあります。`ct send` や `ct spawn --prompt-file` のプロンプトは、タスク全体ではなく、タスクファイルを指す 1〜2 行にしてください。例: `Read /abs/task.md and do what it says. Write your report to /abs/result.md.``ct spawn` と同様、`ct send` も事前に許可されておらず、そのターミナルで orchestration が有効な場合を除き、そのつど Claude Code があなたに確認します。Neovim からは `send(id, prompt)` で同じことができ、リクエスト番号を返します（失敗したときは nil とメッセージ）。

`ct orchestrate on|off|status` は、呼び出し元のターミナルの orchestration の設定を変更または表示し、`orchestration: on` または `orchestration: off` を出力します（`status` も同じ形式です）。有効な間は、`ct spawn` と `ct send` を確認なしで実行できます。`--settings` で渡した権限は Claude Code の起動後に変更できないため、claude-deck の `PreToolUse` hook が、そのターミナルの素の `ct spawn …` / `ct send …` という Bash コマンドに限って「許可」を返す仕組みです。`ct orchestrate` 自体は事前に許可されていません。一度承認すれば、それがそのセッションの間の同意になります。Claude には、あなたが orchestration を求めた場合（たとえば `/orchestrate`）を除き、自分で有効にしないよう伝えています。Neovim から切り替えることも（`set_orchestration()`、`:ClaudeDeck orchestrate on|off`）、有効にした状態でターミナルを起動することも（`--orchestrate`）できます。設定はターミナルごとで、既定は無効です。`cli.allow_orchestration = true` にすると、新しいターミナルすべてで有効になります（fork は元のターミナルの設定を引き継ぎます）。`ct list` に表示されます。

`ct wait <番号>... [--timeout <秒>]`（既定 600）は、すべての番号について、最新のリクエストが完了する、ターミナルがあなたの対応待ち（`attention`）になる、終了する、または存在しない、のいずれかになるまで待ちます。リクエストを一度も送っていないターミナルはすぐに終了扱いです（`running` のときは `pending`）。`ct spawn` したターミナルは最初のプロンプトがリクエストなので、起動直後でも待てます。`waiting` だけでは完了になりません。リクエストが受信され、そのうえで停止する必要があります。待つ処理は `ct` スクリプトの中のループで、Neovim を 1 秒おきに確認するだけなので、Neovim は止まりません。最後に `{"timed_out": false, "terminals": {"3": {"status": "done", "request": "r1", "state": "waiting"}}}` を 1 行で出力します。`status` は `done`・`attention`・`exited`・`missing`・`none`（リクエストなしで実行中でない）・`lost`（リクエストが受信されないままターンが終わった）・`pending`（タイムアウト時のみ）です。終了コード 0 は待ちが終わったことだけを意味します（タイムアウトで 2、使い方の誤りで 1）。`attention`・`exited`・`missing`・`none`・`lost` でも 0 になるので、呼び出し側は各ターミナルの `status` を読む必要があります。`ct wait` は読み取るだけなので、許可の確認なしで実行できます。リクエストの完了はターンが終わったことを意味し、作業の成功ではありません。Claude には、作業者が書いた結果を読むよう伝えています。

![ターミナル #4 の Claude が、ターミナルの一覧を表示し、ターミナル #1 の会話を読んでいる画面](docs/images/ja/ct.webp)

> [!WARNING]
> `ct read` は Claude Code の transcript ファイルを読み取ります。このファイルの形式は公開された仕様ではないため、変わる可能性があります。

## 設定

既定値:

```lua
require("claude-deck").setup({
    cmd = { "claude" },
    claude_settings = true, -- hook と `ct` の権限を `claude --settings` で渡す
    title_width = 60, -- タスク名として保持する文字数。winbar では幅に合わせてさらに切り詰める
    statusline = true, -- window のステータスラインに cwd と session id を表示する（false なら cwd を winbar に表示）
    width_ratio = 0.4,
    dir_roots = {}, -- 例: { "~/src" }。直下のディレクトリを pick_dir() の候補にする
    zoxide = true, -- `zoxide query --list` の結果も pick_dir() の候補にする
    labels = {
        idle = "New",
        running = "Running",
        waiting = "Waiting",
        attention = "Needs you",
        exited = "Exited",
        untitled = "(new task)",
    },
    notify = {
        enabled = false, -- デスクトップ通知は既定で off
        states = { "waiting", "attention" },
        skip_when_watching = true,
        delay = 2000, -- 送るまでの待ち時間（ミリ秒）。0 ですぐに送る
        method = "auto", -- "terminal-notifier"、"osc"、"osascript"、"notify-send"
        notifier = nil, -- function({ title, subtitle, body, state, terminal })
    },
    keymaps = { -- false で無効
        -- ターミナルの中だけで有効なキー
        normal_mode = "<C-q>",
        window = false, -- 例: "<C-w>"
        send_esc = "<C-]>", -- Claude に <Esc> を送る
        -- send_location() を呼ぶ、ノーマルモードとビジュアルモードのグローバルなキー
        send_location = false, -- 例: "<leader>cp"
    },
    renderer = "classic", -- "classic" | "fullscreen" | false（Neovim の環境の CLAUDE_CODE_NO_FLICKER、なければ Claude Code の `tui` に従う）
    scrollback = 100000, -- ターミナルのバッファの 'scrollback'（上限 100000）。false なら変更しない
    auto_insert = true, -- ターミナルの window に入ったらターミナルモードにする
    keep_alive_on_quit = true, -- 最後の window で :q しても Neovim を終了せず、動いているターミナルを非表示にする
    picker = "auto", -- "auto" | "fzf-lua" | "select"
    focus = {
        tree = "auto", -- "auto" | false | function(cwd)
    },
    snapshot = {
        enabled = true, -- restore() 用にターミナルのスナップショットを書く
        keep = 20, -- 残すファイルの総数（0: 無制限）
        keep_days = 14, -- ほかの Neovim のファイルをこの日数が過ぎたら削除（0: 無制限）
    },
    cli = {
        enabled = true, -- `ct` を PATH に入れ、許可の確認なしで実行できるようにする（`ct spawn`・`ct send`・`ct orchestrate` を除く。`allow_orchestration` を参照）
        system_prompt = true, -- `ct` のことを Claude に伝える
        auto_title = true, -- `ct title` でターミナルに名前を付けるよう Claude に伝える（`ct title` 自体はどちらでも使える）
        spawn_limit = 3, -- `ct spawn` で起動した、終了していないターミナルの最大数
        spawn_permission_mode = nil, -- フラグなしの `ct spawn` に使う `--permission-mode`（default・acceptEdits・plan・auto・bypassPermissions。nil: Claude Code 自身の既定）。bypassPermissions は権限確認をすべて無効にする（サンドボックス専用）
        allow_orchestration = false, -- 新しいターミナルでの既定値: `ct spawn` と `ct send` を確認なしで実行できるようにする（`ct orchestrate` を参照）
        usage = true, -- transcript からトークン使用量を集計する（`ct list`・ステータスライン）。false なら、そのための transcript の読み込みをしない
    },
})
```

状態名を日本語にする例:

```lua
opts = {
    labels = {
        idle = "新規",
        running = "実行中",
        waiting = "入力待ち",
        attention = "確認待ち",
        exited = "終了",
        untitled = "(新しいタスク)",
    },
}
```

### ハイライト

状態の既定の色は [Okabe-Ito](https://jfly.uni-koeln.de/color/) のパレットをもとに、色相だけでなく明るさでも区別できるようにしており、色覚の違いがあっても見分けられます。

| グループ | 既定 |
| --- | --- |
| `ClaudeDeckIdle` | グレー |
| `ClaudeDeckRunning` | 空色 |
| `ClaudeDeckWaiting` | 黄色 |
| `ClaudeDeckAttention` | 朱色 |
| `ClaudeDeckExited` | 暗いグレー |
| `ClaudeDeckCwd` | `Directory` へのリンク |

## 仕組み

- 各ターミナルは `claude --settings <json>` で起動します。この JSON で [hook](https://docs.claude.com/en/docs/claude-code/hooks) を登録し、hook が `bin/claude-deck-hook` を呼びます。このスクリプトが `$NVIM` 経由（`nvim --server $NVIM --remote-expr`）でイベントを Neovim に伝えます。`~/.claude/settings.json` は変更しないので、他の場所で起動した `claude` には影響しません。
- ターミナルは `$CLAUDE_DECK_ID` で識別します。

### `--settings` を使わない場合

`claude_settings = false` にすると、`--settings` を付けずに `claude` を起動します。hook が届かないため、状態表示・通知・タスク名・`fork()` は動かず、`ct` も実行のたびに許可の確認が出ます。

これらを使いたい場合は、自分の Claude Code の設定（`~/.claude/settings.json` など）に hook を登録してください。登録する JSON は `:ClaudeDeck settings` で確認できます。hook のスクリプトは claude-deck の外では何もしないので、全体の設定に登録しても安全です。

## 制約

- Claude を中断しても `Stop` hook が発火しないため、次のプロンプトを送るまで状態が「Running」のままになります。
- macOS で、ターミナルアプリの中でタブやペインを切り替えても、フォーカスが外れたとは判定されません。
- ターミナルは 1 つの Neovim の中だけで管理しているため、Neovim を終了すると消えます（セッションは `claude --resume` で再開できます）。`:qa`（または動いているターミナル以外の window での `:q`）で Neovim を終了すると、確認なしで Claude のセッションもすべて終了します。
- `:q!` と `ZQ` はターミナルのバッファを破棄するため、Neovim が終了しない場合でもその Claude のセッションは終了します。
- classic では、window が狭くなったとき（集中モードを開いたときなど）に、Claude Code がそれまでの出力の一部を消し損ね、古い出力の断片（行の末尾だけが残った行など）がスクロールバックに残ることがあります。これは普通のターミナルで大きさを変えたときの classic の挙動と同じで、プラグインからは防げず、Ctrl+L でも断片は消えませんが、新しい出力と入力欄は正しく描画されます。window の大きさを頻繁に変えるなら `renderer = "fullscreen"` にするか、集中モードを使い終えてメインのタブに戻り、Claude に何か出力させれば、以降は正常に描画されます。断片を消すには、Claude が入力を待っているときに `redraw()`（`:ClaudeDeck redraw`）を実行します。Claude Code を終了し、同じ window で同じセッションを `claude --resume` で開き直すので、会話全体が今の幅で描き直されます。数秒かかります。

## ヘルプ

Neovim の中でも、同じ内容のドキュメントを読めます。英語版と日本語版があり、日本語版は次のコマンドで開けます。

```vim
:help claude-deck@ja
```

`set helplang=ja,en` にしておくと、`:help claude-deck` で日本語版が開きます。

## ヘルスチェック

```vim
:checkhealth claude-deck
```

## 開発

```sh
sh tests/smoke.sh
```

## ライセンス

MIT
