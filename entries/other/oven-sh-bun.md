---
name: "Bun"
genre: "other"
url: "https://github.com/oven-sh/bun"
repo: "oven-sh/bun"
license: "unknown"
stars: 97554
language: "Rust"
created: "2021-04-14"
updated: "2026-12-26"
forks: 5296
open_issues: 4436
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 2138564
archived: false
flags: ["unverified"]
risk_notes: "Anthropicによる買収、Claude Codeでの利用、月間ダウンロード数は今回確認した公式READMEでは裏付けられていない。リポジトリのLICENSE情報は提供された測定値でunknownのため、MITライセンスとの投稿主張は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AshQuant_sol/status/2136761907902054471"]
fetched_at: "2026-12-26T10:21:46.175387+00:00"
---

# Bun

## 出来ること

- JavaScriptおよびTypeScriptアプリ向けの統合ツールキット。単一の`bun`実行ファイルにランタイム、スクリプト実行、Node.js互換のパッケージマネージャー、テストランナーを備え、バンドラーも提供する。READMEには`bun run index.tsx`、`bun test`、`bun install <pkg>`などの例がある。

## 目的・背景

- 公式READMEは、複数の開発ツールを個別に扱わず、単一実行ファイルで利用できるJavaScript/TypeScript向けツールキットとして説明している。高速性やNode.jsの代替としての説明はREADME上のプロジェクト説明であり、ここでは独立した性能検証として扱わない。

## 依存関係

- READMEによると、ランタイムはRustで書かれ、JavaScriptCoreを基盤にしている。

## 実行条件

- README記載の対応OSはLinux（x64/arm64）、macOS（x64/Apple Silicon）、Windows（x64/arm64）。Linuxはカーネル5.6以降を強く推奨し、最低要件は5.1。x64のCPU要件は別途公式ドキュメント参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README掲載の例: `bun run index.tsx`でTypeScript/JSXファイルを実行、`bun test`でテスト、`bun install <pkg>`でパッケージを導入。READMEはインストール方法として公式インストールスクリプト、Windows用PowerShellコマンド、npm、Homebrew、Dockerも案内している。

## 変更履歴

- 2026-12-26: 初回登録
