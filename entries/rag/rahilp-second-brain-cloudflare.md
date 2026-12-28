---
name: "Second Brain for AI"
genre: "rag"
url: "https://github.com/rahilp/second-brain-cloudflare"
repo: "rahilp/second-brain-cloudflare"
license: "MIT"
stars: 1050
language: "TypeScript"
created: "2026-05-09"
updated: "2026-12-27"
forks: 152
open_issues: 11
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 81624
archived: false
flags: ["unverified"]
risk_notes: "READMEは意味検索、対応クライアント、機能上の効果を説明しているが、独立した動作検証は確認していない。README記載の英語向け埋め込みモデルと多言語設定の説明はあるものの、具体的な対応言語一覧は不明。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/vzcode/status/2137370480835260855"]
fetched_at: "2026-12-28T03:23:49.456600+00:00"
---

# Second Brain for AI

## 出来ること

- Cloudflare Workerを共通の永続メモリとして使い、MCPまたはREST経由でClaude、ChatGPT、Cursor、Codex CLIなどから記憶を保存・検索・更新できる。READMEは意味による検索、分類、重複・矛盾検出、記憶間の関連付け、チーム共有、期限リマインダーなどを機能として説明している。ベクトル検索が利用できない場合も保存とキーワード検索は継続すると記載。

## 目的・背景

- 複数のAIツール間でプロジェクト情報や決定事項、好みを共有し、各アプリで同じ文脈を繰り返し入力する手間を減らすための個人・チーム向けメモリ基盤。

## 依存関係

- READMEの構成説明ではCloudflare Workers、D1、Vectorize、Workers AI、KVを使用する。デスクトップアプリからの利用方法も案内されている。

## 実行条件

- Cloudflareアカウントにデプロイして利用する構成。READMEはデスクトップアプリ経由の開始方法とCloudflareへのデプロイ、手動導入を案内している。詳細な必要プランや全バージョン条件はここで確認できる記載範囲にない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、デスクトップアプリでセットアップするか、リポジトリの「Deploy to Cloudflare」手順から自分のCloudflareアカウントへデプロイする。デプロイ後、MCPまたはRESTに対応するAIクライアントをWorkerへ接続する。

## 変更履歴

- 2026-12-28: 初回登録
