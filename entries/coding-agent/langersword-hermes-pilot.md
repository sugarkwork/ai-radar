---
name: "Hermes Pilot"
genre: "coding-agent"
url: "https://github.com/LangerSword/hermes-pilot"
repo: "LangerSword/hermes-pilot"
stars: 7
forks: 0
open_issues: 1
size_kb: 5596
language: "Python"
created: "2026-11-11"
updated: "2026-11-18"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 27
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2123265032553124275"]
fetched_at: "2026-12-24T18:28:41.781014+00:00"
---

# Hermes Pilot

## 出来ること

- Hermesから永続的なtmuxセッションを開き、画面をテキストで読み、文字やキーを送り、パターン待ちを行う。セッションはツール呼び出しをまたいで維持され、人が同じpaneに接続して引き継げる。READMEには24個のツールと、terminal backendを永続シェルに切り替える機能が記載されている。画面をピクセルとして扱わないためGUIアプリには対応しない。これらはREADMEの説明で、独立した実機検証ではない。

## 目的・背景

- Hermesの通常のterminal toolはパイプ経由でコマンドを実行するため、質問やキー入力を待つ対話型プログラムを扱いにくいという課題に対し、プライベートなtmux serverとセッションを使ってTTYを提供する。画面をテキストとして取得し、操作後にパターンまたはpaneの静止を待てる。

## 依存関係

- tmux 3.xがPATH上に必要。READMEではPython依存関係なしとされている。terminal backend切替にはHermesの再起動と `plugins.isolation: in_process`（README記載では既定値）が必要。

## 実行条件

- Hermesプラグインとして導入する。README記載の対応条件はHermes >= 0.22、Python 3標準ライブラリ、tmux 3.x。backend切替後はagent外から `hermes gateway restart` を実行する手順が記載されている。セッションを閉じない場合は実行が続くことがあり、README記載の `hermes pilot killall` でツール用セッションを整理できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/LangerSword/hermes-pilot ~/.hermes/plugins/pilot`、`hermes plugins enable pilot`。次のセッションで `hermes pilot list` からセッションを確認し、`hermes pilot attach live1` で接続する。backendを使う場合は `hermes pilot backend on` の後、Hermesを再起動する。

## 変更履歴

- 2026-12-24: 初回登録
