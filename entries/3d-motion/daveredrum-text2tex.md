---
name: "Text2Tex"
genre: "3d-motion"
url: "https://github.com/daveredrum/Text2Tex"
repo: "daveredrum/Text2Tex"
license: "unknown"
stars: 625
language: "Python"
created: "2023-03-20"
updated: "2024-02-19"
forks: 29
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 126911
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134197042830348643"]
fetched_at: "2026-12-22T10:50:25.580825+00:00"
---

# Text2Tex

## 出来ること

- テキストプロンプトから3Dメッシュ用のテクスチャを生成します。READMEによると、深度対応画像拡散モデルへのインペインティングと複数視点の部分テクスチャ合成を使い、次の視点を選ぶ方式も含みます。

## 目的・背景

- READMEは、複数視点から高解像度の部分テクスチャを段階的に生成し、ビュー間で不整合や引き伸ばしアーティファクトが蓄積するのを抑える手法として説明しています。性能優位性はREADME中の著者らの実験結果の主張です。

## 依存関係

- README記載のセットアップでは、Python 3.9.15、PyTorch 1.12.1、torchvision 0.13.1、torchaudio 0.12.1、CUDA Toolkit 11.3、PyTorch3D、xformers、およびrequirements.txt記載パッケージを導入します。ControlNet Depth2img利用のため、control_sd15_depth.pthを取得してmodels/ControlNet/models/に置く手順も示されています。

## 実行条件

- READMEではUbuntu 20.04 LTS、PyTorch 1.12.1とCUDA 11.3の構成でテストしたと記載し、NVIDIA GPUのVRAM 12 GB以上を最低条件として挙げています。独自メッシュは三角形化し、Y軸を上、+Z方向を正面、原点基準に配置し、バウンディングボックスの最大長を約1にする前処理を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、conda環境をPython 3.9.15で作成し、指定バージョンのPyTorchとCUDA Toolkit、PyTorch3D、xformers、requirements.txtのパッケージを導入します。ControlNet重みを所定の場所に配置した後、デモは./bash/run.shで実行します。独自メッシュでは必要な向き・スケール等に前処理し、python scripts/generate_texture.pyに入力・出力先、OBJ名、プロンプト等のオプションを指定します。READMEにはメッシュの正規化・回転用スクリプトと、実行例の各種パラメータも掲載されています。

## 変更履歴

- 2026-12-22: 初回登録
