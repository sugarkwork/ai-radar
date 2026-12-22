---
name: "MiniMax H3 Audio T8"
genre: "video-gen"
url: "https://github.com/T8mars/comfyui-minimax-h3-audio-T8"
flags: ["unverified"]
risk_notes: "READMEはGPL-3.0-or-laterと記載するが、GitHub APIのライセンス判定はunknown。個別モデル・外部資源には別の利用条件がある。 GitHub APIでライセンスを確認できていません。"
repo: "T8mars/comfyui-minimax-h3-audio-T8"
stars: 1337
forks: 90
open_issues: 6
size_kb: 31593
language: "Python"
created: "2026-08-05"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 26
commits_90d: 69
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ahab_developer/status/2134533803297390652"]
fetched_at: "2026-12-21T08:03:02.966304+00:00"
---

# MiniMax H3 Audio T8

## 出来ること

- 作者の説明では、参考画像・音声を使う動画生成、口パク、カメラワーク編集、長尺動画の分割処理を支援する。実験的なMoBackではテキスト、背景画像、編集済みキーフレームを使った背景変更と再照明を扱う。

## 目的・背景

- ComfyUIでMiniMax H3の動画と音声を制御するためのノード集。基本生成、音声制御、長尺動画などのワークフロー例を収録。作者は声紋の精度、逐語的な同期、継ぎ目のない出力、16GB環境での汎用性能を保証していない。

## 依存関係

- H3の主モデル、Qwen、動画・音声VAEは別途用意する。追加機能のモデルや外部プログラムは機能ごとに異なる。TopazとDLSSの後処理にはそれぞれの実行条件がある。

## 実行条件

- ネイティブH3対応の比較的新しいComfyUIが必要。モデルを指定ディレクトリに配置し、ワークフローのプレースホルダーを自分のモデルと素材に置き換える。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI/custom_nodesで `git clone https://github.com/T8mars/comfyui-minimax-h3-audio-T8.git minimax-h3-audio-T8` を実行する。
2. H3主モデル、Qwen、動画・音声VAEをそれぞれ `models/diffusion_models`、`models/text_encoders`、`models/vae` に配置する。
3. ComfyUIを完全に終了して再起動し、ブラウザーを更新する。
4. `examples/workflows/01-basic-generation` の基本生成例を選び、モデルと素材を置き換える。

## 変更履歴

- 2026-12-22: 初回登録
