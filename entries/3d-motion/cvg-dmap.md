---
name: "DMap"
genre: "3d-motion"
url: "https://github.com/cvg/dmap"
repo: "cvg/dmap"
license: "Apache-2.0"
stars: 146
language: "Python"
created: "2026-12-21"
updated: "2026-12-23"
forks: 10
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2207
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果は独立実測していない。実行にはLinux、NVIDIA GPU、Python 3.12以上、CUDA版PyTorch 2.13以上、Triton 3.7以上が必要。利用する各モデルの重みと、特徴上で学習されたマッチャーには非商用ライセンスがあるとREADMEに記載されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136597872728830463"]
fetched_at: "2026-12-26T04:23:40.918143+00:00"
---

# DMap

## 出来ること

- 写真フォルダまたは動画を入力し、カメラ姿勢・カメラ内部パラメータ・密な深度マップを推定する。LoopMap、Pi4、VGGT-Omegaのいずれかが初期再構成を生成し、dense matcherが複数ビュー間の画素対応を求め、GPU上のdense bundle adjustmentで姿勢・内部パラメータ・深度をまとめて精緻化する。出力はCOLMAPモデル、融合点群（PLY）、画像ごとの深度マップ、姿勢、設定ファイル。

## 目的・背景

- feed-forward 3Dモデルの初期再構成に、密なビュー間マッチングとbundle adjustmentを組み合わせ、写真や動画からの3D再構成を行うツールとして公開されている。

## 依存関係

- READMEのQuick startでは、Linux、NVIDIA GPU、Python 3.12以上、CUDA版PyTorch 2.13以上、Triton 3.7以上を要求。CコンパイラとPythonヘッダーは初回利用時のTritonモジュールのビルドに必要。モデルごとに追加依存関係と重み取得手順が異なり、LoopMapはHugging Faceのアクセス承認とログイン、VGGT-Omegaは規約への同意とログインが必要。Pi4の重みはアクセス申請不要と記載。

## 実行条件

- READMEのQuick startに記載された基本手順は、リポジトリをcloneし、LoopMap・Pi4・VGGT-Omegaのいずれかを選んで依存関係と重みを導入し、`dmap reconstruct photos/ --model loopmap --out result/ --weights weights/`の形式で実行する。動画は同じコマンド形式で入力でき、例では`--fps 4`を指定。初回のGPUではカーネルをビルドし、その後はキャッシュを再利用すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/cvg/dmap`で取得し、READMEにある選択モデル別のインストール・重み取得コマンドを実行する。続いて写真フォルダなら`dmap reconstruct photos/ --model pi4 --out result/ --weights weights/`、動画なら入力を動画ファイルにして`--fps 4`などを指定する。スマートフォンやカメラの写真では、レンズ歪みを扱うため`--camera-model SIMPLE_RADIAL`を検討するようREADMEが案内している。

## 変更履歴

- 2026-12-26: 初回登録
