---
name: "Hermes HUD"
genre: "coding-agent"
url: "https://github.com/joeynyc/hermes-hud"
repo: "joeynyc/hermes-hud"
license: "MIT"
stars: 961
language: "Python"
created: "2026-03-31"
updated: "2026-11-19"
forks: 69
open_issues: 14
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 479
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2135223849826300078"]
fetched_at: "2026-12-22T17:30:31.807334+00:00"
---

# Hermes HUD

## 出来ること

- 公式READMEによると、`~/.hermes/` のデータを読み取り、会話やスキル、訂正履歴、メモリ容量、ツール利用傾向、プロジェクトなどを対話式TUIで表示する。9個のタブ、4種類のテーマ、スナップショット差分、cron監視、ヘルスチェックなどを備えると説明されている。これらはREADMEの機能説明であり、独立した動作確認は行っていない。

## 目的・背景

- Hermesエージェントの状態をターミナル上で見渡すためのダッシュボードとして、READMEで紹介されている。

## 依存関係

- README記載の実行要件はPython 3.11以降。インストール手順では仮想環境を作成し、`pip install -e .` を実行する。

## 実行条件

- READMEはmacOSとLinuxで動作すると記載している。エージェントデータの既定ディレクトリは `~/.hermes`。必要に応じて `HERMES_HOME`、`HERMES_HUD_PROJECTS_DIR`、`HERMES_HUD_NOBOOT` を設定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
git clone https://github.com/joeynyc/hermes-hud.git
cd hermes-hud
python3.11 -m venv venv
source venv/bin/activate
pip install -e .
hermes-hud
```
READMEには `hermes-hud --text` でテキスト要約を出力する方法も記載されている。

## 変更履歴

- 2026-12-22: 初回登録
