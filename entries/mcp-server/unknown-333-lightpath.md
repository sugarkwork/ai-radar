---
name: "Lightpath"
genre: "mcp-server"
url: "https://github.com/Unknown-333/Lightpath"
repo: "Unknown-333/Lightpath"
license: "MIT"
stars: 9
language: "JavaScript"
created: "2026-10-28"
updated: "2026-12-25"
forks: 0
open_issues: 9
commits_30d: 40
commit_cadence: "daily"
commits_90d: 100
size_kb: 239617
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認できた範囲では、元投稿にある「compareTo」オプションと、Claude Code・Cursor・VS Code・Kiro等5クライアントの初期化設定およびツール一覧のCI確認は確認できないため、ここでは機能として記載していない。READMEは、例外後の行はV8に実行回数がなくunknown扱いになると説明している。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KOF97AI/status/2136816346415689883"]
fetched_at: "2026-12-26T15:25:38.351646+00:00"
---

# Lightpath

## 出来ること

- React + Nodeアプリで、エージェントがボタンやリンクを操作した際に実行されたブラウザー側・サーバー側のコード行、関数ごとの実行回数、実行されなかった行をトレースとして返すMCPサーバー。READMEには、HTTPリクエストを送ってバックエンドの実行コードを返す機能や、2つのトレースを比較する`diff_traces`も記載されている。回答は最大16,000文字。

## 目的・背景

- 画面上の操作結果だけでは原因が分かりにくい不具合調査で、操作に対応して実行されたコード経路をエージェントが確認できるようにする。READMEはV8のカバレッジを用いると説明している。README掲載のケーススタディは、バグを仕込んだ例での1回の実行記録であり、一般的な効果の独立実測ではない。

## 依存関係

- READMEに明記された実行条件はNode.js 22.12以上、およびChromeまたはEdge。セットアップ例は`npx @lightpath-dev/cli init --agent claude-code`。Playwright MCPとの併用設定として`--with-playwright`も記載されている。

## 実行条件

- READMEはReactをブラウザーで実行し、`package.json`に`dev`スクリプトがあるNodeサーバーを対象として案内している。Next.jsは`next dev`で対応すると記載。最初のツール呼び出し時にLightpathが開発サーバーとブラウザーを起動し、エージェント終了時に停止するとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アプリのフォルダーで`npx @lightpath-dev/cli init --agent claude-code`を実行し、続けて`npx @lightpath-dev/cli doctor`で初期化内容を確認する。エージェントを再起動してから、調べたい不具合を伝える。READMEにはデモを試すコマンドとして`npx @lightpath-dev/cli try`もある。

## 変更履歴

- 2026-12-26: 初回登録
