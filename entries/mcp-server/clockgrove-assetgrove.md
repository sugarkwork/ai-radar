---
name: "Assetgrove"
genre: "mcp-server"
url: "https://github.com/clockgrove/assetgrove"
repo: "clockgrove/assetgrove"
stars: 2
forks: 0
open_issues: 2
size_kb: 17648
language: "TypeScript"
created: "2026-11-07"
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
sources: ["https://x.com/cutetoxicguy/status/2133910153061658924"]
fetched_at: "2026-12-23T10:54:05.687411+00:00"
---

# Assetgrove

## 出来ること

- ゲーム用の静止画、スプライト列、3Dモデル、音声を生成し、仕様チェックと出所記録を伴ってリポジトリに保存する。CLIとMCPサーバーを提供する。READMEによればMCPではconfirm以外のコマンドをツールとして公開する。候補の比較、選択、人による承認を行える。

## 目的・背景

- ゲーム素材の生成から採用までを、スタイル設定や出力仕様、出所の記録とともに管理する。作者は犬の動画からリグ付き3Dモデルを作成した例を掲載している。記載された生成費用2.19ドルは作者の報告であり、独立測定値ではない。

## 依存関係

- Node.js 26以降、Git、Git LFSが必要。有料工程には生成プロバイダーのキーが必要。READMEはプロバイダー側での支出上限設定を案内している。

## 実行条件

- ゲームのGitリポジトリ内で利用する。MITライセンスで、ホスト型サービスは提供しない。生成プロバイダーへの料金は直接請求される。READMEによればクイックスタートの手順1〜5はキー不要で生成費用も発生しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install -D @clockgrove/assetgrove` で導入する。
2. `npx assetgrove settings change --limit provider=vercel-ai-gateway,kind=key-budget,usd=20,period=monthly` を実行し、表示されたIDで `npx assetgrove confirm` を実行する。
3. `git lfs install` と `npx assetgrove doctor --json` で準備状況を確認する。
4. `npx assetgrove init --directory . --profile-preset sprite-32 --style-preset cozy-storybook --world "My World"` で初期化する。
5. 素材仕様をJSONで用意し、READMEの `plan --dry-run` 例で費用を伴わない計画を作る。
6. 有料生成時はキーを安全に環境変数へ設定し、`plan` と `apply` を実行する。
7. 実行結果のcontact.pngを比較し、`pick` で候補を選ぶ。人が `approve` するまでレビューは保留となる。既存の3Dモデルは `stage-source` を使う手順もある。

## 変更履歴

- 2026-12-23: 初回登録
