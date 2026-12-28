---
name: "IsoLift"
genre: "3d-motion"
url: "https://github.com/Sentnet/IsoLift"
repo: "Sentnet/IsoLift"
license: "Apache-2.0"
stars: 11
language: "Python"
created: "2026-12-21"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 20764
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく登録で、独立した実機検証は未実施です。READMEでは4 GB/8 GBのVRAM目標をRTX 5090上でアロケータ制限して確認したとしていますが、物理的な4 GB/8 GB GPUでの動作は未確認です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137594431746507153"]
fetched_at: "2026-12-28T22:28:49.693220+00:00"
---

# IsoLift

## 出来ること

- 単一のアイソメトリックスプライトから、カメラ空間の法線、相対高さ、スケール比を推定します。アルファを保持した法線・高さのPNGプレビューと、全予測値を含む`geometry.npz`を出力します。READMEの説明では、レンダラー側で予測データをキャッシュし、3Dオブジェクトと深度テストしながら異なる照明で再利用できます。

## 目的・背景

- 手描きスプライトを、描き直さずに照明を変えて使えるゲーム用アセットへ持ち上げることを目的としています。READMEは、隠れた面、絶対スケール、描き込まれた光は単一視点から曖昧であり、細い物体や半透明の縁にはアーティファクトが出る場合があると説明しています。

## 依存関係

- READMEの導入手順は`requirements.txt`からPython依存関係をインストールします。GPU推論ではCUDA対応のPyTorch 2.8.0を推奨しています。推論には別途、8.29 GBの`isolift.safetensors`チェックポイントが必要です。

## 実行条件

- Python 3.11または3.12。LinuxとmacOS向けの導入コマンドが掲載されています。システムRAMは16 GB以上を推奨。入力は透明余白付きの512×512 RGBA PNGまたはスプライトのフォルダです。学習時の固定カメラは正投影、方位角45°、仰角30°。この角度以外や透視投影、真のアイソメトリック投影の35.26°では推定が不可靠になる場合があります。CPU実行例と、CUDA 8 GB以上向け高速モード、4 GB向け低VRAMモードのコマンドがあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Python 3.11/3.12の仮想環境を作成して`python -m pip install -r requirements.txt`を実行します。README記載の配布先から`isolift.safetensors`をリポジトリ直下に置き、例として`python infer_fast.py examples/windmill.png`を実行します。低VRAMまたはCPUでは`infer_low_vram.py`を使い、CPUは`--device cpu`を指定します。予測は出力先に法線・高さPNGと`geometry.npz`として保存されます。

## 変更履歴

- 2026-12-28: 初回登録
