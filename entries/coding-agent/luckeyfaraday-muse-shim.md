---
name: "muse-shim"
genre: "coding-agent"
url: "https://github.com/luckeyfaraday/muse-shim"
repo: "luckeyfaraday/muse-shim"
license: "MIT"
stars: 8
language: "Python"
created: "2026-08-06"
updated: "2026-08-06"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 147
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/beautysheep1/status/2135044624842682838"]
fetched_at: "2026-12-22T02:32:51.777770+00:00"
---

# muse-shim

## 出来ること

- Meta Muse Code の Responses API リクエストをローカル shim で受け、Codex OAuth、ログイン済み Claude Code CLI、または OpenAI Responses 互換の汎用エンドポイントへ転送する。Muse の `/model` メニューからモデルを切り替える方式が README に記載されています。

## 目的・背景

- Muse 自体を変更せず、ローカルのプロトコル shim を介して複数のモデル提供元を利用する構成です。README は非公式ツールと説明しています。

## 依存関係

- Python 3.10 以上。実行時の pip 依存は標準ライブラリのみ。利用するモードに応じて Muse Code CLI と、Codex CLI の認証、Claude Code CLI のインストール・ログイン、または Responses 互換の上流エンドポイントが必要です。

## 実行条件

- README の基本手順はリポジトリを clone して `./muse-shim run` を実行し、Muse 内で `/model` を開いて `Codex · …` または `Claude · …` を選択するものです。`run` はローカル proxy と Muse を起動し、Muse 終了時に proxy を停止します。generic モードは OpenAI Responses 形式を必要とし、Chat Completions のみのサーバーには別途 adapter が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README 記載の手順: `git clone https://github.com/luckeyfaraday/muse-shim.git`、`cd muse-shim`、必要に応じて `codex login` と `claude login` を行い、`./muse-shim run` を実行します。Muse の `/model` から利用するモデルを選択します。

## 変更履歴

- 2026-12-22: 初回登録
