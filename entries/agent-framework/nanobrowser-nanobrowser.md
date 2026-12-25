---
name: "Nanobrowser"
genre: "agent-framework"
url: "https://github.com/nanobrowser/nanobrowser"
repo: "nanobrowser/nanobrowser"
stars: 14655
forks: 1585
open_issues: 121
size_kb: 2470
language: "TypeScript"
created: "2024-12-31"
updated: "2026-12-04"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 34
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2133504228270178638"]
fetched_at: "2026-12-25T07:17:53.684857+00:00"
---

# Nanobrowser

## 出来ること

- サイドパネルの自然言語指示でページの読み取り、クリック、入力、タブ移動を行う。タブグループごとの並行タスク、画像・ファイル添付、CSVやMarkdownの保存、音声入力、会話履歴の編集・書き出しに対応するとREADMEは説明する。Askモードでは送信・削除・アップロード等の前に確認を求め、Autoモードでは進行する。サイト別にAllow、Ask、Blockを設定できる。

## 目的・背景

- ブラウザー内の操作をクラウドまたはローカルのLLMに指示するための拡張機能。READMEによると、ブラウザー制御層が要素IDと操作結果を扱い、ページ変更後の古いIDによる誤操作を防ぐ設計になっている。作者は権限確認を見落とす可能性やプロンプトインジェクションへの保護が完全ではないことも明記している。

## 依存関係

- ソースビルドにはNode.js 24 LTSとpnpm 10（固定版10.34.7）が必要。操作用モデルにはtool calling対応が必要。クラウド利用では選択したプロバイダーのAPIキーを使用する。Ollamaでは拡張機能を許可するOLLAMA_ORIGINS、LM StudioではCORSの有効化が必要とされる。

## 実行条件

- READMEがサポートするブラウザーはChromeとEdge。Firefox、Safari、Opera、Arc、Brave等は非サポート。ローカルモデルには16kトークン以上のコンテキストを推奨し、単純で明確なタスクに向くと作者は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Chrome Web Storeから拡張機能を追加する。Edgeでは他のストアの拡張機能を許可する。初期設定画面またはSettings → Providersでクラウドプロバイダーかローカルモデルを接続する。ツールバーのアイコンまたはAlt+Shift+Nでサイドパネルを開き、タスクを入力する。ソースから導入する場合はリポジトリをcloneし、corepack enable、pnpm install、pnpm buildを実行する。拡張機能管理画面でDeveloper modeを有効にしてdistをLoad unpackedで読み込む。

## 変更履歴

- 2026-12-25: 初回登録
