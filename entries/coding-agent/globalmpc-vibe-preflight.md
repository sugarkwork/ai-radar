---
name: "vibe-preflight"
genre: "coding-agent"
url: "https://github.com/globalmpc/vibe-preflight"
repo: "globalmpc/vibe-preflight"
license: "MIT"
stars: 75
language: "JavaScript"
created: "2026-11-05"
updated: "2026-11-20"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1591
archived: false
flags: ["unverified"]
risk_notes: "READMEによると監査はファイルの読み取りのみで、アプリや稼働中のサーバー、エンドポイントは検査しない。ホスティング管理画面だけにある設定は質問として扱われる。AIによる指摘には人による確認が必要で、機微情報や金銭を扱うアプリの専門的なセキュリティレビューの代替ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124465468299677851"]
fetched_at: "2026-12-27T02:15:26.872105+00:00"
---

# vibe-preflight

## 出来ること

- アプリのコードを読み、セキュリティ、依存パッケージ、コスト・濫用リスク、未完成コード、デプロイ準備、Docker/Podman、主要ホスティングサービス、Dockerfile/Containerfile、Claude Codeのエージェント設定をチェックする。結果を利用者向けの report.md と修正用の技術詳細 details.md に出力し、修正対象を利用者に確認する。フルスキャン後に利用者が同意すれば、スクリプトで評価カード画像も作成できる。

## 目的・背景

- vibe-coded app を公開する前に確認し、問題点を平易な説明と技術詳細にまとめるClaude CodeスキルとしてREADMEに記載されている。READMEはデモを「実際の実行をもとに要約」と説明するが、提示例の結果は独立検証ではない。

## 依存関係

- READMEに記載された条件: 手動インストールのスクリプトは Node 18+ が必要。パッケージの存在・既知の脆弱性確認では、利用者に一度確認してからパッケージ名とバージョンをレジストリに送る。評価カード生成用スクリプトはネットワーク接続も追加インストールも不要とされる。

## 実行条件

- Claude Code、Codex、OpenCodeなどにインストールして使用する。README記載の起動例は `/vibe-preflight`、Codexでは `$vibe-preflight`（または `/skills`）。監査はファイルを読むだけで、アプリ実行・サーバースキャン・稼働中エンドポイントのテストは行わない。KubernetesマニフェストとHelm chartは未対応。修正後の再確認やビルド・テストの範囲はエージェント環境に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推奨インストール方法は `npx skills add globalmpc/vibe-preflight`。インストール後、Claude Codeで `/vibe-preflight` を実行する。特定領域なら `/vibe-preflight security`、フォルダー指定なら `/vibe-preflight apps/api`、レポート言語指定なら `/vibe-preflight lang=ja` のように指定できる。修正はスキルが問題を提示した後、利用者が選んで承認する。

## 変更履歴

- 2026-12-27: 初回登録
