---
name: "Video Light Transfer"
genre: "video-gen"
url: "https://github.com/gokayfem/video-light-transfer"
flags: ["unverified"]
risk_notes: "サンプル動画と深度モデルはコードのMITライセンスの対象外であり、それぞれの利用条件は未確認。"
repo: "gokayfem/video-light-transfer"
stars: 39
forks: 1
open_issues: 0
size_kb: 2851
language: "Python"
created: "2026-12-27"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/Machinedelusion/status/2137958574781305015"]
fetched_at: "2026-12-30T04:27:52.561810+00:00"
---

# Video Light Transfer

## 出来ること

- 一方の動画から変化する光の信号を推定し、もう一方の動画の既存画素に照明を適用する。READMEによると、対象動画の動きや質感を使い、音声があれば出力に含める。通常のRGB動画だけでは照明や材質を一意に復元できず、元の照明が残る場合がある。

## 目的・背景

- 光源側の動画から方向別のRGB重みを推定し、対象側の相対深度と表面法線を使って再照明する。READMEは、影の推定が画面内で見える深度面の近傍に限られると説明している。

## 依存関係

- Python 3.12、FFmpeg、curl、C++17対応の`c++`コンパイラを使用する。Python依存パッケージは`system/requirements.txt`で指定され、深度推定にはDepth Anything V2 Smallを使用する。

## 実行条件

- READMEの対象環境はmacOSまたはLinux。深度モデルはCPUで動作し、シェーダーは各プロセスの初回インポート時にローカルでコンパイルされる。セットアップ後のレンダリングはローカルで行われ、APIキーは不要。実機での動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、Python 3.12の仮想環境を作成して`python -m pip install -r system/requirements.txt`を実行する。`python tools/fetch.py --demo`でモデルとサンプルを取得し、`python system/transfer.py data/jellyfish.mp4 data/peony.mp4 bloom.mp4 --rig examples/peony.json --track aquarium.npz`で例を実行する。毎回新しい出力パスを使う。独自の動画には`python system/studio.py`で起動する画面も利用できる。READMEのサンプル映像には点滅光が含まれる。

## 変更履歴

- 2026-12-30: 初回登録
