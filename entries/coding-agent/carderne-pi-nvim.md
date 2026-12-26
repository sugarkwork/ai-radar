---
name: "pi-nvim"
genre: "coding-agent"
url: "https://github.com/carderne/pi-nvim"
repo: "carderne/pi-nvim"
license: "MIT"
stars: 113
language: "Lua"
created: "2026-03-01"
updated: "2026-12-12"
forks: 29
open_issues: 4
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 8
size_kb: 1754
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124397500186374306"]
fetched_at: "2026-12-26T22:41:41.585711+00:00"
---

# pi-nvim

## 出来ること

- Neovimから起動中のPiセッションへ、プロンプト、現在のファイル、ビジュアル選択範囲、またはバッファ全体を送信できます。`:PiSessions`で実行中のPiセッションを一覧・切替できます。README記載の機能で、独立した動作確認はしていません。

## 目的・背景

- Piを一方のターミナルで、Neovimをもう一方で動かし、エディターからPiへコンテキストを渡すためのブリッジです。Pi側の拡張がソケットを開き、Neovimプラグインが接続してJSONメッセージを送ります。

## 依存関係

- Pi拡張とNeovimプラグインで構成されます。Neovim側の導入例としてlazy.nvimが示されています。READMEには個別のバージョン要件や追加依存パッケージの一覧はありません。

## 実行条件

- PiとNeovimをそれぞれ起動して利用します。Unix系ではPi拡張がUnixソケットを開き、`/tmp/pi-nvim-sockets/`に接続情報を書き込みます。Windowsでは名前付きパイプを使い、`%TEMP%/pi-nvim-sockets/`にマニフェストを書き込みます。Neovimプラグインはマニフェストを走査して接続先を検出します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pi側で`pi install npm:pi-nvim`を実行し、Piで`/reload`します。Neovim側はlazy.nvimのプラグイン指定に`{ "carderne/pi-nvim" }`を追加し、設定で`require("pi-nvim").setup()`を呼び出します。PiとNeovimを別々のターミナルで起動後、Neovimで`:Pi`を実行して送信内容とプロンプトを入力し、EnterでPiへ送信します。既定では通常モードとビジュアルモードの`<leader>p`も`:Pi`に割り当てられます。

## 変更履歴

- 2026-12-26: 初回登録
