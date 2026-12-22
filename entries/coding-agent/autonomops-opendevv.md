---
name: "OpenDevv"
genre: "coding-agent"
url: "https://github.com/AutonomOps/OpenDevv"
repo: "AutonomOps/OpenDevv"
license: "unknown"
stars: 82
language: "TypeScript"
created: "2026-12-15"
updated: "2026-12-22"
forks: 30
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 279594
archived: false
flags: ["unverified"]
risk_notes: "READMEはデモでシミュレートされたモデル応答とプルリクエストを使用すると明記している。ライセンスは取得済みの資料から確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TheArthiAI/status/2134163559085183385"]
fetched_at: "2026-12-22T11:33:06.088052+00:00"
---

# OpenDevv

## 出来ること

- READMEの説明では、コードグラフを使ったコード探索、AIによるコード編集支援、変更の確認、プルリクエストレビューを一つのワークスペースで扱う。ChromeとElectronで動作するとしている。モデル応答やPRを含むデモはシミュレーションを使用する。

## 目的・背景

- コード検索結果の並べ替えなどの変更について、関連コードを探し、編集前の確認項目を作り、変更を確認・レビューする流れを示す。これらはREADME記載のユースケース。

## 依存関係

- ソースから起動する場合、Node.js 22.13以上とpnpm 12.29.0が必要とREADMEに記載。ローカルモデル利用では、互換モデルとプロジェクト依存関係を事前にダウンロードするとしている。

## 実行条件

- README記載のクイックスタートはNode.js 22.13以上で `npx @autonomops/opendevv`（デスクトップ）または `npx @autonomops/opendevv --web`（ブラウザー版）。ソースからはリポジトリをcloneし、ルートで `pnpm install --frozen-lockfile`、`pnpm web` を実行する。Electron版は `pnpm electron`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.13以上を用意し、`npx @autonomops/opendevv --web` を実行してブラウザー版を起動する。ソースから使う場合は、公式READMEにある手順で依存関係をインストールして `pnpm web` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
