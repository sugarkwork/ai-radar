---
name: "lemo-animi"
genre: "video-gen"
url: "https://github.com/lemomo-ai/lemo-animi"
repo: "lemomo-ai/lemo-animi"
license: "unknown"
flags: ["unverified"]
risk_notes: "提示されたREADME範囲ではリポジトリのライセンス条件を確認できません。 GitHub APIでライセンスを確認できていません。"
stars: 730
forks: 79
open_issues: 0
size_kb: 83792
language: "Python"
created: "2026-11-16"
updated: "2026-11-23"
archived: false
commits_30d: 0
commits_90d: 17
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Leviwoyun/status/2123304802616832101"]
fetched_at: "2026-12-24T20:03:25.793564+00:00"
---

# lemo-animi

## 出来ること

- 一文の指示から、ストーリーとショット表の作成、キャラクター・背景・アクションシートの画像生成、画像の切り出しとコードによるコマ撮り風アニメーション、音声の追加、ローカルレビュー画面での修正を行うストップモーション短編制作スキル。READMEでは動画生成モデルを使わず、画像とコードで動きを作ると説明している。

## 目的・背景

- Codexで一文からストップモーション短編を制作することを目的とする。READMEはClaude Codeでも利用できると説明している。

## 依存関係

- README記載の必要条件はmacOSまたはLinux、ffmpeg、Python 3.11–3.13またはuv。Codex利用時はCodex組み込み画像生成を使う。Claude Code利用時はCodexまたは別の画像モデルを使う構成が記載されている。

## 実行条件

- Codexではマーケットプレイスを追加してプラグインを導入し、新しいチャットを開始する。Claude Codeではプラグインを導入後、`/reload-plugins`または新しいセッションを開始する。READMEはClaude Codeの自動モード利用にも手順を示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexで `codex plugin marketplace add lemomo-ai/lemo-animi`、続けて `codex plugin add lemo-animi@lemomo-ai` を実行し、新しいチャットで一文の制作指示を入力する。

## 変更履歴

- 2026-12-24: 初回登録
