---
name: "TencentARC/WorldBind — surfel記憶を使うカメラ制御動画生成"
genre: "video-gen"
url: "https://github.com/TencentARC/WorldBind"
repo: "TencentARC/WorldBind"
license: "unknown"
stars: 15
language: "Python"
created: "2026-12-29"
updated: "2026-12-31"
forks: 2
open_issues: 2
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 16903
archived: false
flags: ["unverified"]
risk_notes: "README上の順位・評価値や画質維持効果は作者側の記載であり、独立検証は未確認。README本文の入力が途中で終わっているため、最短手順の後半と記載されたライセンスバッジのリンク先内容は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Machinedelusion/status/2138804146497012148"]
fetched_at: "2027-01-01T21:15:26.414769+00:00"
---

# TencentARC/WorldBind — surfel記憶を使うカメラ制御動画生成

## 出来ること

- カメラ制御動画を生成するモデル。READMEによると、明示的な3D surfel形状と過去のキーフレームのテクスチャを組み合わせたメモリを使い、繰り返し訪れる視点での細部維持と一貫性を狙う。50-stepのWorldBind-Baseと、few-step蒸留版のWorldBind-Fastを公開。これらの効果説明とORBIA順位はREADMEにある作者側の主張で、独立検証は未確認。

## 目的・背景

- READMEは、長い生成や同じ場所への再訪で生じるドリフトを抑え、細部と再訪時の整合性を維持することを目的として説明している。

## 依存関係

- README記載の環境・依存: Linux、BF16対応NVIDIA GPU、Python 3.12、uv、ffmpeg/ffprobe、PyTorch 2.10.0（CUDA 12.8向け）。動画生成またはメモリキャッシュ準備にはDepth Anything 3とUFM-Gの指定リビジョンが必要とされる。

## 実行条件

- Ubuntu/Debian向けセットアップ例を掲載。OpenGLライブラリが不足する場合はlibgl1とlibegl1を導入する手順がある。モデル重み、DA3深度推定モデル、UFM対応付けモデルも別途用意する。README記載条件での実機実行は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneし、Python 3.12環境と依存パッケージをセットアップして、WorldBind-Fast/BaseおよびDA3/UFMの重みを用意する。`python -m scripts.inference.run_worldbind` に例のmanifest/assets、モデル設定、transformer、checkpointを渡して `--check-only` で読み込みを確認し、`--max-chunks 2` で2チャンク（65フレーム）のプレビュー生成を実行する手順が示されている。入力READMEはFast実行例の途中で終わっており、後続手順は確認できない。

## 変更履歴

- 2027-01-01: 初回登録
