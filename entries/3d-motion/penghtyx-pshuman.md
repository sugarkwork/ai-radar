---
name: "PSHuman"
genre: "3d-motion"
url: "https://github.com/pengHTYX/PSHuman"
repo: "pengHTYX/PSHuman"
stars: 467
forks: 35
open_issues: 22
size_kb: 119086
language: "Python"
created: "2024-09-16"
updated: "2024-12-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/dogahack/status/2124809683550560300"]
fetched_at: "2026-11-24T04:29:37.276936+00:00"
---

# PSHuman

> 出典の確認日時: 2026-11-24 04:29 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、着衣人物の単一画像から詳細な形状とリアルな外観を持つ3D人物を再構成し、テクスチャ付きメッシュとレンダリング動画を出力すると説明されています。著者は処理時間を「1分以内」と述べていますが、独立した実測値ではありません。

## 目的・背景

- 論文「PSHuman: Photorealistic Single-image 3D Human Reconstruction using Cross-Scale Multiview Diffusion」の公式実装です。READMEによると、2024年11月にSMPL条件を必要としない版が公開されています。

## 依存関係

- README記載のセットアップでは、Python 3.10、PyTorch 2.1.0、torchvision 0.16.0、torchaudio 2.1.0、CUDA 12.1用のPyTorchパッケージ、Kaolin 0.17.0、およびrequirements.txtの依存パッケージを使います。SMPL-X関連モデルはREADME記載のOneDrive配布先から取得する必要があります。

## 実行条件

- READMEでは、解像度768で学習した現行モデルの最低VRAM要件を40GB超としています。入力画像の背景をClipdropまたはrembgで除去してRGBA画像を用意し、CUDA環境で推論を実行します。これはREADMEの説明であり、こちらで実機検証した結果ではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、conda環境をPython 3.10で作成し、指定バージョンのPyTorchとKaolin、requirements.txtの依存パッケージをインストールします。SMPL-X関連モデルを用意し、人物画像の背景を除去してRGBA画像をデータディレクトリに置きます。続いてinference.pyを実行し、設定ファイルconfigs/inference-768-6view.yamlとモデルpengHTYX/PSHuman_Unclip_768_6viewsを指定します。crop_sizeは720または740、seedは42または600に調整でき、出力はoutに保存されます。

## 変更履歴

- 2026-12-05: 初回登録
