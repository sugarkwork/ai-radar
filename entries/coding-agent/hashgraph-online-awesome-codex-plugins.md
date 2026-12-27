---
name: "Awesome Codex & ChatGPT Plugins"
genre: "coding-agent"
url: "https://github.com/hashgraph-online/awesome-codex-plugins"
flags: ["unverified"]
risk_notes: "READMEは掲載要件として中央スキャンの正規化スコア75/100以上を定めているが、個々の掲載物のスキャン結果や安全性はここでは確認していない。掲載物の機能・品質も各配布元で確認が必要。"
repo: "hashgraph-online/awesome-codex-plugins"
stars: 1789
forks: 790
open_issues: 135
size_kb: 348474
language: "Python"
created: "2026-03-28"
updated: "2026-12-27"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/awe0_io/status/2125057646386721172"]
fetched_at: "2026-12-27T20:22:12.449277+00:00"
---

# Awesome Codex & ChatGPT Plugins

## 出来ること

- READMEによると、Codex互換のプラグインマーケットプレイスとして、公式・コミュニティ製プラグインやSkillsなどを一覧し、リポジトリ内のミラーされたプラグインバンドルをインストール元にできる。掲載項目には開発・ワークフロー向けツールなどが含まれる。

## 目的・背景

- CodexとChatGPT向けのプラグイン、Skills、関連リソースをまとめたキュレーションリスト。READMEでは、掲載するプラグインに中央スキャンの正規化スコア75/100以上を必須としている。

## 依存関係

- READMEには投稿前チェックとして `pipx run plugin-scanner lint .` と `pipx run plugin-scanner verify .` が記載されている。マーケットプレイス利用にはCodex CLI、Codexデスクトップアプリ、またはIDE拡張のいずれかを使う手順が示されている。

## 実行条件

- CLIではCodexのマーケットプレイス機能でGitリポジトリを追加し、`--ref 'main'` と `--sparse '.agents/plugins'`、`--sparse 'plugins'` を指定する手順。デスクトップアプリ／IDE拡張では設定のPluginsからマーケットプレイスURLを追加する手順がある。READMEは、rawの `marketplace.json` URLではなくGitリポジトリURLを指定するよう説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIの場合は `codex plugin marketplace add 'https://github.com/hashgraph-online/awesome-codex-plugins.git' --ref 'main' --sparse '.agents/plugins' --sparse 'plugins'` を実行し、`codex plugin list --source awesome-codex-plugins` で一覧、`codex plugin install <plugin-name> --source awesome-codex-plugins` で選んだプラグインをインストールする。

## 変更履歴

- 2026-12-27: 初回登録
