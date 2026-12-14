---
name: "sleepytoken"
genre: "coding-agent"
url: "https://github.com/erkamyaman/sleepytoken"
repo: "erkamyaman/sleepytoken"
flags: ["unverified"]
risk_notes: "READMEに記載された機能・手順の実用性と再現性は未確認。"
stars: 1341
forks: 128
open_issues: 23
size_kb: 9532
language: "Rust"
created: "2026-12-08"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/linfeng733/status/2132418481287258526"]
fetched_at: "2026-12-14T11:00:25.431110+00:00"
---

# sleepytoken

## 出来ること

- READMEは、Claude Code、Codex、Gemini CLIなどインストール済みのエージェントを使い、ノートやエージェントセッションから作業候補を集めて優先順位を付け、選んだ作業を実行するツールと説明している。作者の説明では、作業結果はレポートとして保存され、投稿や送信は自動で行わない。これらはREADME上の説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、利用枠のリセット前に残った使用量を、未着手のアイデアや調査、リポジトリの修正に使うことを目的として説明している。料金や利用枠の扱いは利用するエージェントや契約に依存する。

## 依存関係

- READMEの手順では、利用するAIエージェントがPATH上にインストールされていることを前提としている。デモ動画などの生成にはffmpegまたはvhsが必要な場合があると記載されている。

## 実行条件

- READMEにはmacOS、Linux、Windows向けの配布バイナリがあると記載されている。例として `brew install sleepytoken`、`npm install -g sleepytoken`、`cargo install sleepytoken` による導入と、`sleepytoken status`、`sleepytoken ideas`、`sleepytoken run --until 07:30` の実行例が示されている。エージェントごとにヘッドレス実行方式や権限設定が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Homebrew、npm、またはCargoでインストールし、`sleepytoken status` でエージェントと使用枠を確認、`sleepytoken ideas` で候補を確認してから、`sleepytoken run --until 07:30` を実行する。特定の作業を指定する例は `sleepytoken run "research how every coding agent reports its usage limits" --until 08:00`。

## 変更履歴

- 2026-12-14: 初回登録
