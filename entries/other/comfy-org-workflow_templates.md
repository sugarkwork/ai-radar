---
name: "ComfyUI Workflow Templates"
genre: "other"
url: "https://github.com/Comfy-Org/workflow_templates"
repo: "Comfy-Org/workflow_templates"
stars: 1619
forks: 306
open_issues: 98
size_kb: 6834988
language: "TypeScript"
created: "2025-02-28"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2135622515485720600"]
fetched_at: "2026-12-23T09:05:28.857705+00:00"
---

# ComfyUI Workflow Templates

## 出来ること

- ComfyUIの公式ワークフローテンプレートと再利用可能なサブグラフを収録。テンプレート閲覧サイトも提供する。

## 目的・背景

- テンプレート選択画面やノードパレットで利用するワークフローを管理・配布する。ファイル名は外部リンクやモデル参照にも使われるため、既存ファイルの改名には注意が必要。

## 依存関係

- サイトはAstro製。READMEではサイト開発にpnpm、ワークフロー追加にComfyUIとComfyUI_frontendを使用する。

## 実行条件

- テンプレート開発時はComfyUI_frontendの開発環境を準備する。ワークフロー作成時はComfyUIを --disable-all-custom-nodes 付きで起動するようREADMEが指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI_frontend/.env に DISABLE_TEMPLATES_PROXY=true を設定し、npm run dev で起動する。
2. このリポジトリの templates を frontend の public にコピーする。
3. ComfyUIでワークフローを作成し、Save → Export でJSONを取得する。
4. templates/ と bundles.json を編集してバンドルを割り当てる。バージョン更新・リリース時にはマニフェスト同期が必要。

## 変更履歴

- 2026-12-23: 初回登録
