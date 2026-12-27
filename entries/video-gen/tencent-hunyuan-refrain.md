---
name: "Refrain"
genre: "video-gen"
url: "https://github.com/Tencent-Hunyuan/Refrain"
flags: ["unverified"]
risk_notes: "添付READMEはインストール・実行手順の途中より前で途切れているため、実行条件、依存関係、チェックポイント準備、Quickstart、ライセンス条件は確認できない。README記載の性能・効果は独立検証していない。 GitHub APIでライセンスを確認できていません。"
repo: "Tencent-Hunyuan/Refrain"
stars: 7
forks: 2
open_issues: 0
size_kb: 61869
language: "Python"
created: "2026-11-13"
updated: "2026-11-23"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2125103620643226041"]
fetched_at: "2026-12-27T22:44:09.050865+00:00"
---

# Refrain

## 出来ること

- READMEによると、Refrainはテキスト・画像・動画の参照を共有タイムライン上のショットに割り当て、単一の拡散パスで複数ショット動画を生成するモデル。ショットごとの参照尺が生成尺と異なる場合も扱い、共有スタイル指示とショット別の説明を組み合わせる設計とされる。

## 目的・背景

- 異なるスタイルの参照をショットごとに与えた際、内容や動きを保ちながら映像全体の見た目をそろえる課題を扱う。READMEでは、同じ元動画から切り出したショットを個別に編集して参照同士のスタイルを食い違わせ、未編集の元動画を再構成する自己教師あり学習を説明している。可変尺の参照を含むデータセットをDurMix-300Kと呼ぶ。これらは著者の説明であり、効果の独立実測を示すものではない。

## 依存関係

- READMEの学習データ作成説明では、ショット検出にTransNetV2、画像編集にFLUX.1 Kontext、クリップの尺変更にSkyReels-V3、編集の動画への伝播に深度条件付きWanモデル、クリップのフィルタリングにQwen3-VLとTransNetV2を挙げている。これらが公開推論コードの実行時依存かどうかは、添付READMEの範囲から確認できない。

## 実行条件

- 添付READMEの取得範囲では、対応OS、必要なGPUやメモリ、Python・ライブラリのバージョン、チェックポイントの取得条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの取得範囲にInstallation、Checkpoint Preparation、Quickstartの本文が含まれていないため、再現可能な実行手順は確認できない。方式の説明では、参照を共有タイムライン上の対象位置に置き、全体向けのスタイル指示と必要に応じたショット別テキストを指定する。

## 変更履歴

- 2026-12-27: 初回登録
