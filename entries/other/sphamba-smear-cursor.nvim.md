---
name: "smear-cursor.nvim"
genre: "other"
url: "https://github.com/sphamba/smear-cursor.nvim"
repo: "sphamba/smear-cursor.nvim"
license: "GPL-3.0"
stars: 2105
language: "Lua"
created: "2024-11-15"
updated: "2026-12-14"
forks: 30
open_issues: 11
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 298
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2135597067469025577"]
fetched_at: "2026-12-24T05:50:38.361569+00:00"
---

# smear-cursor.nvim

## 出来ること

- Neovimのカーソルをスミア効果付きでアニメーション表示する。バッファ間・ウィンドウ間や近接行への移動、挿入モードでのスミアを設定できる。スミアを使わずカーソル移動を滑らかにする設定例もある。

## 目的・背景

- READMEでは、Neovideのアニメーションカーソルに着想を得たプラグインと説明している。主な対象は、グラフィカルな描画機能を持たないテキスト端末やGUI。

## 依存関係

- READMEに記載された必須条件はNeovim 0.10.2。

## 実行条件

- README記載の最低要件はNeovim 0.10.2。プラグイン管理方法としてvim.pack、lazy.nvim、vim-plugが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- lazy.nvimを使う場合、`~/.config/nvim/lua/plugins/smear_cursor.lua`に`return { "sphamba/smear-cursor.nvim", opts = {}, }`を追加する。導入後は`:SmearCursorToggle`または`lua require("smear_cursor").toggle()`で切り替えられる。スミアを速くする設定例では`stiffness`や`damping`等を指定し、描画間隔は`time_interval`で調整する。

## 変更履歴

- 2026-12-24: 初回登録
