---
name: "H3MD Director"
genre: "video-gen"
url: "https://github.com/1113800942/comfy-h3md-director"
repo: "1113800942/comfy-h3md-director"
stars: 39
forks: 9
open_issues: 0
size_kb: 164008
language: "Python"
created: "2026-10-30"
updated: "2026-11-23"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/CY160909/status/2125040957397590433"]
fetched_at: "2026-11-24T08:31:36.393073+00:00"
---

# H3MD Director

> 出典の確認日時: 2026-11-24 08:30 UTC ～ 2026-11-24 08:31 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ComfyUI上でMiniMax H3を使った長尺・複数ショット動画を生成するカスタムノードです。READMEでは、続きのショットを連続したタイムラインで描画するCCW、完成動画の一部を再描画する機能、参照動画の動きを使うモーションコピー、実動画内の人物を置き換える機能を紹介しています。これらの効果は配布者の説明です。

## 目的・背景

- 長い動画を一括で生成し、問題が起きた箇所だけを修正できる制作ワークフローを提供します。READMEは、CCWについて、時間順に処理する窓が重なり部分を引き継ぐ方式と説明しています。

## 依存関係

- MiniMax H3対応のComfyUIが必要です。READMEではComfyUI 0.43以降、CCWによる長尺動画には0.44以降と記載されています。追加のカスタムノードパックやモデルが不足している場合は、ComfyUI-Managerやワークフロー内のモデルリンクを使って導入する手順が案内されています。H3の重みはこのリポジトリに含まれず、モデルには別のライセンスがあるとREADMEに記載されています。

## 実行条件

- READMEは40/50シリーズGPU、VRAM 16 GB以上を最低条件、24 GB以上を推奨として案内しています。RTX 5090での作者報告として、1920×1088の2分20秒の動画を2時間18分で生成した例が記載されています。環境や設定による差はREADMEの記載だけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesでリポジトリをcloneし、ComfyUIを再起動します。テンプレートまたはexample_workflowsからワークフローを開き、画像・参照動画・音楽とショットごとのプロンプトを設定して実行します。初回はLoopノードのstop_afterを1にして最初のセグメントを確認し、続きはresume_from_cacheを有効にして再開する手順がREADMEにあります。

## 変更履歴

- 2026-12-05: 初回登録
