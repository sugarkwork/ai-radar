---
name: "Documentary Collage Motion Studio"
genre: "video-gen"
url: "https://github.com/99phx/documentary-collage-motion"
flags: ["unverified"]
risk_notes: "放送品質という評価は作者の主張。Windowsでの導入条件はREADMEに記載がない。Blenderの要件は概要で5.2+、前提条件で5.0+と表記が異なる。"
repo: "99phx/documentary-collage-motion"
stars: 85
forks: 18
open_issues: 0
size_kb: 77
language: "Python"
created: "2026-12-07"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134906716219388080"]
fetched_at: "2026-12-21T08:28:10.545885+00:00"
---

# Documentary Collage Motion Studio

## 出来ること

- Antigravity向けプラグイン。9:16のドキュメンタリー風コラージュ動画制作に、物理的な登場演出、紙の破断などの遷移、切り抜き、色調処理、効果音の制作手順を提供する。QAは切り抜きと小道具、24フレームのプレビュー、最終MP4と遷移の順に確認する構成。

## 目的・背景

- 静的なスライド風の映像を避け、約30秒に10〜14の視覚的な動きを配置する制作方針をルールとプレイブックにまとめている。

## 依存関係

- Node.js 18+、FFmpeg、Python 3.11または3.12。BlenderはPBR小道具用の任意要件。README内で最低バージョンの表記が一致していない。

## 実行条件

- Antigravityのグローバルプラグイン配置またはワークスペース配置を使用する。READMEのセットアップ例はBashを使用。切り抜き処理にはCPUExecutionProviderを指定する構成が説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの推奨手順に従い、git clone https://github.com/99phx/documentary-collage-motion.git ~/.gemini/config/plugins/documentary-collage-motion で配置する。必要な依存関係を用意し、bash ~/.gemini/config/plugins/documentary-collage-motion/skills/documentary-collage-motion/scripts/setup_env.sh を実行する。次のターンでプラグインが検出されるとREADMEは説明している。Starter Promptsから30秒の制作指示を選び、3段階のQA結果を確認する。

## 変更履歴

- 2026-12-22: 初回登録
