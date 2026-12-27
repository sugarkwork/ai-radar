---
name: "Keyframe"
genre: "video-gen"
url: "https://github.com/anshiwang8/keyframe"
flags: ["unverified"]
risk_notes: "READMEに記載された精度・速度・消費電力などの数値は作者による実験報告で、独立した実測ではない。実験条件や限界はREADMEの記述に基づく。"
repo: "anshiwang8/keyframe"
stars: 14
forks: 0
open_issues: 0
size_kb: 239623
language: "Python"
created: "2026-12-06"
updated: "2026-12-25"
archived: false
license: "AGPL-3.0"
commits_30d: 73
commits_90d: 73
commit_cadence: "daily"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tokufxug/status/2131930795833184466"]
fetched_at: "2026-12-27T05:59:18.862630+00:00"
---

# Keyframe

## 出来ること

- YOLO11m-segを数フレームごとに実行し、オプティカルフローでマスクを移動させ、間のフレームでエッジを補正する動画セグメンテーション手法。READMEはドローンシミュレーターでの人物追跡例も説明している。

## 目的・背景

- READMEによると、毎フレーム検出器を実行する回数を減らしながらセグメンテーション精度を保つことを目指す。作者は、同じメモリとズームを使ったYOLO11m毎フレーム実行がKeyframe 2と新規クリップで同等のIoUになったとも記載している。

## 依存関係

- 提供されたREADME本文では、実行に必要な依存関係を確認できない。

## 実行条件

- 提供されたREADME本文では、インストール方法、対応OS、必要な実行環境を確認できない。README記載の比較実験はNPU推論を使い、AMD Ryzen AI搭載ノートPCで行われたとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文には「Run it」へのリンクがあるが、リンク先の手順本文は入力に含まれていないため、確認できた範囲では具体的な起動手順を記載できない。

## 変更履歴

- 2026-12-27: 初回登録
