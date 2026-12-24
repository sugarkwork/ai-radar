---
name: "Conductor"
genre: "coding-agent"
url: "https://github.com/gemini-cli-extensions/conductor"
repo: "gemini-cli-extensions/conductor"
license: "Apache-2.0"
stars: 3920
language: "Python"
created: "2025-12-17"
updated: "2026-09-01"
forks: 310
open_issues: 80
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 630
archived: false
flags: ["unverified"]
risk_notes: "READMEは大規模プロジェクトや広範な計画・実装でトークン消費が増える場合があると説明しています。実用上の効果は独立検証されていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135696671224799604"]
fetched_at: "2026-12-24T05:52:46.077625+00:00"
---

# Conductor

## 出来ること

- READMEでは、プロジェクトのコンテキストを設定し、機能追加やバグ修正ごとに仕様と実装計画を作成し、承認後にエージェントが計画に沿って実装する流れを説明しています。進捗確認、作業のrevert、計画との照合レビューもコマンドで行えます。

## 目的・背景

- コンテキストをコードと並ぶ管理対象として扱い、プロジェクトのスタイルガイド、技術選定、目標をエージェントの作業に反映することを目指すとREADMEに記載されています。これは作者側の説明で、効果の独立測定ではありません。

## 依存関係

- READMEに記載された利用先はAntigravityとClaude Codeです。その他の依存関係はREADMEの確認範囲では特定できません。

## 実行条件

- Antigravityでは`agy` CLIによる導入、またはリポジトリのcloneとプラグインディレクトリへのリンク手順が示されています。Claude Codeではmarketplaceへの登録後にプラグインをインストールします。READMEはトークン消費が増える場合があると注意しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Antigravityは`agy plugins install https://github.com/gemini-cli-extensions/conductor`で導入できます。導入後、`/conductor:conductor-setup`でプロジェクト情報を設定し、`/conductor:conductor-new-track`で機能またはバグ修正の仕様と計画を作成、計画を承認して`/conductor:conductor-implement`を実行します。Claude Codeでは`/plugin marketplace add gemini-cli-extensions/conductor`の後に`/plugin install conductor`を実行します。

## 変更履歴

- 2026-12-24: 初回登録
