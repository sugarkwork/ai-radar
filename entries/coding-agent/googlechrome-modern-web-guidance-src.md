---
name: "Modern Web Guidance (Source)"
genre: "coding-agent"
url: "https://github.com/GoogleChrome/modern-web-guidance-src"
repo: "GoogleChrome/modern-web-guidance-src"
license: "Apache-2.0"
stars: 12889
language: "TypeScript"
created: "2026-01-27"
updated: "2026-12-12"
forks: 771
open_issues: 392
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 182267
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/GitTrend0x/status/2121400241928695832"]
fetched_at: "2026-12-12T22:19:00.708699+00:00"
---

# Modern Web Guidance (Source)

## 出来ること

- READMEによると、Webプラットフォームの知識、ベストプラクティス、ブラウザー互換性データをスキルとしてコーディングエージェントに提供します。CLIでガイドを検索・取得し、コードベースの古いパターンをスキャンできます。効果の説明はプロジェクトREADMEの記述です。

## 目的・背景

- READMEは、学習データに古いコードが多いためエージェントが旧来の手法を提案しがちだと説明し、現代のWebプラットフォーム機能や実装パターンを案内する目的を掲げています。

## 依存関係

- インストール手順の実行にはNode.js 22以降が必要です。

## 実行条件

- README記載のCLIコマンドは npx modern-web-guidance@latest を使用します。インストールは対話式ウィザードを起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：インストールは `npx modern-web-guidance@latest install`。インストールせず試す場合は `npx modern-web-guidance@latest search "animate a dialog modal backdrop"` でガイドを検索し、`npx modern-web-guidance@latest retrieve "animate-to-from-top-layer"` でID指定のガイドを取得、`npx modern-web-guidance@latest legacy-scan .` でコードベースをスキャンします。Node.js 22以降が必要です。

## 変更履歴

- 2026-12-12: 初回登録
