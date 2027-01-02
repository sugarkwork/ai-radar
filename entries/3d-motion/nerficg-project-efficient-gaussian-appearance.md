---
name: "Compact Neural Appearance Models for Efficient Gaussian Splatting"
genre: "3d-motion"
url: "https://github.com/nerficg-project/efficient-gaussian-appearance"
flags: ["unverified"]
risk_notes: "READMEは論文での比較結果を説明しているが、この確認では数値や独立した再現結果を確認していない。README記載の対応環境・導入条件を使った実機動作も未確認。"
repo: "nerficg-project/efficient-gaussian-appearance"
stars: 46
forks: 5
open_issues: 0
size_kb: 1434
language: "Cuda"
created: "2026-09-06"
updated: "2026-12-31"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 19
commit_cadence: "weekly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130044684256821579"]
fetched_at: "2027-01-02T06:53:28.402166+00:00"
---

# Compact Neural Appearance Models for Efficient Gaussian Splatting

## 出来ること

- 3D Gaussian Splattingの視点依存外観を、球面調和関数（SH）、Spherical Voronoi（SV）、NASG、NASGabor、Neural、球面ベータローブ（SB）から選択できる。Neural方式はプリミティブごとの潜在コードを共有MLPでデコードする構成。WebGLビューアにも6種類の外観モデルとPPISP後処理、ベンチマークモードを実装している。

## 目的・背景

- READMEによると、3DGSでは三次球面調和関数がプリミティブごとのパラメーター、最適化状態、レンダリング時のメモリ転送の多くを占める。複数の外観モデルを同一パイプラインで比較できるFaster-GS拡張として提供されている。論文の比較結果や品質向上の程度は、このREADMEだけでは数値まで確認できない。

## 依存関係

- NeRFICGフレームワークを先にセットアップし、このリポジトリをtiny-cuda-nnサブモジュール込みで配置してから、`python ./scripts/install.py -m FasterGSVDA` を実行する手順。CUDA拡張のビルドではtiny-cuda-nnをコンパイルする。

## 実行条件

- README記載の要件はNVIDIA GPU、Linux（推奨）またはWindows、CUDA SDKと互換性のあるC++コンパイラー、AnacondaまたはMiniconda。CUDA Toolkit 12.8を推奨。WindowsではCUDA 12.8に対応するコンパイラー版が必要とされ、READMEはVisual Studio 2022の19.44.35228を使用したと記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. NeRFICG公式READMEに従って互換性のあるConda環境を準備する。2. `git clone --recursive https://github.com/nerficg-project/efficient-gaussian-appearance.git src/Methods/FasterGSVDA` で配置する。3. `python ./scripts/install.py -m FasterGSVDA` を実行する。READMEはインストール時に不要なエラーや警告が出る場合があり、その場合はコマンドの再実行を試すよう案内している。

## 変更履歴

- 2027-01-02: 初回登録
