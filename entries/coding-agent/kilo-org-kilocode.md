---
name: "Kilo Code"
genre: "coding-agent"
url: "https://github.com/Kilo-Org/kilocode"
repo: "Kilo-Org/kilocode"
license: "MIT"
language: "TypeScript"
created: "2025-03-10"
updated: "2026-12-21"
archived: false
stars: 28375
forks: 3492
open_issues: 1199
size_kb: 901051
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2134235794793751007"]
fetched_at: "2026-12-21T23:00:10.419752+00:00"
---

# Kilo Code

## 出来ること

- 自然言語から複数ファイルのコードを生成・編集するAIコーディングエージェント。READMEでは自己チェック、ターミナルとブラウザーの操作、Marketplaceからの拡張、500以上のモデルとタスク途中のモデル切り替えも説明されている。Codeは実装、Planはアーキテクチャ設計と実装計画、Askはファイルを変更せず質問に回答、Debugは問題の調査を担当する。自動コードレビューの設定案内もある。

## 目的・背景

- VS Code、JetBrains、CLIなど複数の作業環境で使えるオープンソースのコーディングエージェントとしてREADMEに紹介されている。READMEは、モデル提供元の料金で利用でき、開始時にAPIキーは不要と説明している。

## 依存関係

- READMEのCLI導入例はnpm、curl、pnpm、bun、Homebrew、Arch Linux AUR、およびGitHub Releasesのバイナリ。ソースビルドに必要な依存関係の詳細は、このREADME抜粋では確認できない。

## 実行条件

- VS Code拡張、JetBrainsプラグイン、CLI、Web上のCloud Agentが案内されている。CLIは導入後にプロジェクトディレクトリで `kilo` を実行する。READMEはmacOS・Linux向けのHomebrew手順、Arch Linux向けAUR手順、およびWindows・macOS・Linux向けバイナリを記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIの場合、npmなら `npm install -g @kilocode/cli`、pnpmなら `pnpm add -g @kilocode/cli`、bunなら `bun add -g @kilocode/cli` を実行し、対象プロジェクトのディレクトリで `kilo` を起動する。VS Codeでは拡張機能を、JetBrainsではMarketplaceプラグインをインストールする。READMEによると、モデル利用にはアカウントを作成する。

## 変更履歴

- 2026-12-22: 初回登録
