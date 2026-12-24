---
name: "CityDreamer"
genre: "3d-motion"
url: "https://github.com/hzxie/CityDreamer"
repo: "hzxie/CityDreamer"
license: "unknown"
stars: 728
language: "Python"
created: "2023-08-15"
updated: "2026-09-07"
forks: 59
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4214
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行条件はPython 3.8、PyTorch 1.13.1、CUDA 11.7。単一RTX 3090（VRAM 24GB）でのパッチ設定例はREADMEの記載であり、独立した実機検証ではない。GoogleEarthのインスタンスセグメンテーション注釈生成には約1TBのディスク容量が必要と記載。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123219717968015828"]
fetched_at: "2026-12-24T10:51:22.565786+00:00"
---

# CityDreamer

## 出来ること

- 境界のない3D都市の生成を目的とする構成モデル。READMEは、レイアウト、背景要素、個々の建物向けの学習済みジェネレーターと、OSM／GoogleEarthデータセットを案内している。反復デモまたはCLIで推論でき、どちらも画像をパッチに分割する引数を備える。

## 目的・背景

- CityDreamer論文（CVPR 2024）の実装として公開されている。READMEでは、都市レイアウト、背景要素、建物を組み合わせて無制限の3D都市を生成するモデルとして説明されている。

## 依存関係

- README記載の環境はPython 3.8、PyTorch 1.13.1、CUDA 11.7。Python依存関係は`requirements.txt`から導入し、CUDA拡張をコンパイルしてインストールする手順が示されている。

## 実行条件

- 推論用の学習済み重みを所定の`output`配下に配置し、`python3 demo/run.py`で反復デモ、または`python3 scripts/inference.py`でCLIを起動する。CLIの生成動画は`output/rendering.mp4`に出力される。`--patch_height`と`--patch_width`で画像分割サイズを指定できる。READMEの例ではRTX 3090（24GB VRAM）で両方を5に設定し、VRAMに合わせて調整できるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CUDAとPyTorchを用意し、README記載のPython依存関係とCUDA拡張を導入する。README掲載の学習済み重みをダウンロードして推論用の`output`配置に合わせたうえで、`python3 scripts/inference.py`を実行する。重みの配置先は推論スクリプトの実行時引数で変更可能と記載されている。

## 変更履歴

- 2026-12-24: 初回登録
