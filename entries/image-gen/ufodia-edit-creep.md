---
name: "Edit Creep"
genre: "image-gen"
url: "https://github.com/ufodia/edit-creep"
repo: "ufodia/edit-creep"
license: "MIT"
stars: 1
language: "TypeScript"
created: "2026-11-13"
updated: "2027-01-01"
forks: 0
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1598
archived: false
flags: ["unverified"]
risk_notes: "READMEの効果・検出例は作者による説明で、独立した精度評価や実機での動作確認は確認していない。検出は画像処理ヒューリスティックであり、READMEも重要な変化をすべて検出するものではないと説明している。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ai_hakase_/status/2137795003489366470"]
fetched_at: "2027-01-01T08:33:26.061040+00:00"
---

# Edit Creep

## 出来ること

- 元画像と編集後画像をブラウザー内で比較し、ユーザーが指定した編集範囲の外にある差異を番号付き領域、比較クロップで確認できる。比較シート、ヒートマップ、JSONレポートを出力可能。色差（CIELAB ΔE）と構造差（SSIM）などの画像処理ヒューリスティックを使う。READMEは、文字認識や製品精度の証明は行わず、意味のある変化をすべて検出するものでもないと説明している。

## 目的・背景

- AI画像編集で依頼範囲外に生じた色、形状、文字、細部の変化をレビューし、画像ペアと設定を比較資料として確認・出力するためのツール。

## 依存関係

- README記載の導入ではNode.js 24とnpmが必要。ランタイム依存関係は0とREADMEに記載。

## 実行条件

- ブラウザー内で動作し、アカウント、APIキー、モデルのダウンロード、GPUは不要とREADMEに記載。画像形式はブラウザーのデコード対応に依存し、1画像あたり80 MiB上限。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/ufodia/edit-creep.git`、`cd edit-creep`、`npm ci`、`npm run dev` を実行する。表示されたローカルURLを開き、元画像と編集画像を読み込み、意図した編集範囲を塗るか矩形指定して、残る領域を確認する。必要に応じ比較シート、ヒートマップ、JSONレポートを出力する。

## 変更履歴

- 2027-01-01: 初回登録
