---
name: "Claude Code Frontend Skills"
genre: "coding-agent"
url: "https://github.com/JaimeJunr/claude-code-frontend-skills"
repo: "JaimeJunr/claude-code-frontend-skills"
license: "unknown"
stars: 24
language: "JavaScript"
created: "2026-09-26"
updated: "2026-12-21"
forks: 4
open_issues: 3
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 49
size_kb: 120740
archived: false
flags: ["unverified"]
risk_notes: "READMEはRemotionのスキルリポジトリにライセンスファイルがないと記載。対象リポジトリ自体のライセンスは確認できていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138002615732490294"]
fetched_at: "2027-01-01T12:10:51.003660+00:00"
---

# Claude Code Frontend Skills

## 出来ること

- Claude Code向けに複数のフロントエンド設計スキル、プラグイン、エージェントをまとめて導入できる。`frontend-stack`はタスクに応じて主担当スキルを1つ、補助スキルを最大2つ選び、スキル間の競合ルールを提供する。READMEには、スキルの一覧、用途、インストール方法も記載されている。

## 目的・背景

- 個別に導入した設計スキルが同じタスクに重複して反応したり、アニメーションやデザイン規則で食い違ったりする問題を調整するためのマーケットプレイスとして説明されている。

## 依存関係

- Claude Codeのプラグイン機構を使う。任意の追加機能には個別の条件がある。READMEでは、`hyperframes`にNode 22と`hyperframes` CLI、`design-mobile-apps`に有料Sleek APIと`SLEEK_API_KEY`が必要とされている。Remotion用スキルは同梱されず、別途導入する案内がある。

## 実行条件

- Claude Codeでマーケットプレイスを追加し、必要なプラグインを個別にインストールする。プロジェクト共有設定だけではプラグインはインストールされず、新しいマシンでは各自の環境でインストールが必要。プラグインはセッション開始時に読み込まれるため、インストール後に新しいセッションを開始する手順がREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで`/plugin marketplace add JaimeJunr/claude-code-frontend-skills`を実行し、続けて`/plugin install frontend-stack@frontend-stack`など必要なプラグインをインストールする。導入済みスキルの重複を避けるため、元リポジトリから同じものを入れている場合は先にそちらをアンインストールするようREADMEは案内している。

## 変更履歴

- 2027-01-01: 初回登録
