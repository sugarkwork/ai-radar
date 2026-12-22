---
name: "Pixel Studio"
genre: "image-gen"
url: "https://github.com/alanfrigo/pixel-studio"
repo: "alanfrigo/pixel-studio"
license: "MIT"
flags: ["unverified"]
risk_notes: "投稿にある、マスク外のRGBAバイト保持や選択範囲のアニメーション再生成については、添付READMEの範囲では確認できません。READMEに記載された機能説明と投稿者の説明を区別してください。"
stars: 79
forks: 10
open_issues: 2
size_kb: 6326
language: "TypeScript"
created: "2026-11-19"
updated: "2026-12-11"
archived: false
commits_30d: 0
commits_90d: 12
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2135321957176647849"]
fetched_at: "2026-12-22T17:00:21.116760+00:00"
---

# Pixel Studio

## 出来ること

- 公式READMEは、スプライト、アイコン、スプライトシート、シームレステクスチャ、オートタイル、タイルマップ、ゲームUIの生成・編集・アニメーション・書き出しを説明しています。画像モデルの出力から見かけ上のピクセルグリッドを復元し、背景除去、アルファ二値化、整数倍スケーリングを行うとしています。

## 目的・背景

- READMEは、汎用画像モデルの「ピクセルアート」出力には、端数グリッドやアンチエイリアス、偽の透過背景などが起こり得ると説明し、ゲーム向けにグリッド制御とアセット管理を行う目的を掲げています。これらはREADMEの説明であり、ここで独立に実測した結果ではありません。

## 依存関係

- READMEの概要にはNext.js 16、TypeScript、Python 3.14とPillow、SQLiteが記載されています。

## 実行条件

- READMEはローカル実行・セルフホスト型で、Next.jsアプリ、バックグラウンドワーカー、SQLite、ローカルディスク上のファイルを使うと説明しています。simulated providerでAPIキーなしのワークフロー試用が可能としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの範囲には具体的なローカルインストール手順が含まれていないため、手順は記載していません。

## 変更履歴

- 2026-12-22: 初回登録
