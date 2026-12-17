---
name: "Hermes House Rules"
genre: "coding-agent"
url: "https://github.com/AIverflow/hermes-house-rules"
repo: "AIverflow/hermes-house-rules"
license: "MIT"
stars: 6
language: "Python"
created: "2026-11-11"
updated: "2026-11-11"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 2771
archived: false
flags: []
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2121815476053402023"]
fetched_at: "2026-12-17T10:16:53.283537+00:00"
---

# Hermes House Rules

## 出来ること

- Hermes tool callに対して、コマンドとフラグまたは正規表現に一致する呼び出しを拒否し、設定したフォルダ外へのアクセスを制限する。ルールはプロフィールのconfig.yamlに記述し、次のセッションから適用される。拒否理由は会話に通知され、通知できなかった場合は /rules で確認できる。READMEは、スクリプト、実行時に組み立てられるパス、別コマンドによる同等操作などは検知できない場合があると説明している。

## 目的・背景

- READMEによると、指示を忘れる、または無視するエージェントへの対策を対象としている。悪意あるエージェント向けではなく、セキュリティ境界ではない。強い隔離が必要な場合はHermes Docker terminal backendを使うよう案内している。

## 依存関係

- Hermes Agentのプラグイン。READMEではHermes Agent v0.22.7でテストしたと記載。プラグイン検証時に `--install-deps` を使う手順があるが、依存パッケージの一覧はこのREADMEには記載されていない。

## 実行条件

- README掲載の導入手順は、Hermesプロフィールを作成し、プラグインファイルをそのプロフィールのpluginsディレクトリへコピーして、validate、doctor、enableを実行する。既存gatewayがある場合はプラグインの再読み込みが必要なことがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、個人用プロフィールとは別のプロフィールを作成する: `hermes profile create work --no-skills --no-alias`。プロジェクトフォルダからplugin.yaml、__init__.py、commands.py、history.py、rules.py、runtime.pyを `~/.hermes/profiles/work/plugins/house-rules` にコピーし、`hermes -p work plugins validate "$DEST" --install-deps`、`hermes -p work plugins doctor house-rules --ci`、`hermes -p work plugins enable house-rules` を実行する。次に `~/.hermes/profiles/work/config.yaml` の `plugins.entries.house-rules.settings` 以下へfoldersやrulesを設定し、新しいセッションを開始する。READMEには、git pushの強制フラグ、npm install、再帰的rm、ダウンロード内容をshellへパイプするコマンドの設定例がある。

## 変更履歴

- 2026-12-17: 初回登録
