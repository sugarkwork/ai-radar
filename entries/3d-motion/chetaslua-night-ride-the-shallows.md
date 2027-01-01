---
name: "Night Ride: The Shallows"
genre: "3d-motion"
url: "https://github.com/ChetasLua/night-ride-the-shallows"
repo: "ChetasLua/night-ride-the-shallows"
license: "unknown"
stars: 11
language: "Python"
created: "2027-01-01"
updated: "2027-01-01"
forks: 0
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 627
archived: false
flags: ["unverified"]
risk_notes: "ライセンスは確認できていません。README記載の実行条件・所要時間・機能は作者の説明であり、独立した実機検証はありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/leaf_sanren/status/2139033911787135031"]
fetched_at: "2027-01-01T19:45:28.947315+00:00"
---

# Night Ride: The Shallows

## 出来ること

- PythonコードからBlender Cyclesを使って、ペリカンと旧式バイクが登場する白黒の20秒映像を生成する構成です。READMEは480フレーム、4K、音声付きと説明しています。水・煙・布のシミュレーションや音もコードで生成するとしています。

## 目的・背景

- READMEによると、リポジトリ内のテキストファイルを元に映像全体を生成し、画像・3Dモデル・テクスチャ・フォント・録音・モーションキャプチャ素材を含めない構成です。

## 依存関係

- README記載の演算用依存はNumPy、SciPy、Numba、OpenCV、NVIDIA Warp、PyTorchです。

## 実行条件

- フレーム描画にはLinux、NVIDIA RTX GPU、Blender 4.5 LTS、ffmpeg、セットアップ時のインターネット接続が必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例: `python3 render.py setup --blender /path/to/blender` の後に `python3 render.py frames 348 --scale .5` を実行すると、`out/frames/f348.png` にフレームを書き出します。全編の例は `python3 render.py frames 0-479 --scale 2`、`python3 render.py sound`、`python3 render.py film` です。

## 変更履歴

- 2027-01-01: 初回登録
