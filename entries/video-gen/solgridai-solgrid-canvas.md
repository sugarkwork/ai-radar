---
name: "SolGrid Canvas"
genre: "video-gen"
url: "https://github.com/solgridai/solgrid-canvas"
repo: "solgridai/solgrid-canvas"
stars: 32
forks: 2
open_issues: 1
size_kb: 10065
language: "TypeScript"
created: "2026-12-25"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138515501181727146"]
fetched_at: "2026-12-31T13:17:36.810748+00:00"
---

# SolGrid Canvas

## 出来ること

- スクリプト、参照画像、ショットごとのプロンプト、first frame、クリップ、音声を一つのキャンバスで扱う。キャラクターや製品画像を複数ショットに関連付け、個別ショットを再生成できる。READMEではClaude Code、Codex、DSH、WorkBuddy、pi、OpenCodeとの連携を案内。画像・動画・音声の生成はSolGrid CLIとアカウント残高が必要で、キャンバス単体では生成しない。

## 目的・背景

- READMEは、動画制作に使う素材やショットをローカルの一つのボードにまとめ、既存のAIエージェントから操作できるキャンバスとして説明している。プロジェクトは通常ファイルのオープン形式で保存される。

## 依存関係

- 基本起動にはNode.js 22.19以降とgitが必要。画像・動画・音声生成にはSolGrid CLIと残高のあるSolGridアカウントが必要。動画の一部を作り直す場合はffmpegも必要。

## 実行条件

- READMEのQuick startではリポジトリをcloneして `npm start` を実行する。macOSとLinuxでテストし、Windowsは一部のみ自動テスト済みと記載。生成時はプロンプトとノードに関連付けたファイルがSolGridへアップロードされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.19以降とgitを用意し、`git clone https://github.com/solgridai/solgrid-canvas.git`、`cd solgrid-canvas`、`npm start` の順に実行する。エージェント連携は `node bin/solgrid-canvas.mjs install --agent claude`（例）を実行してエージェントを再起動する。生成機能を使う場合は別途 `npm i -g @solgridai/cli` と `solgrid login` を行う。

## 変更履歴

- 2026-12-31: 初回登録
