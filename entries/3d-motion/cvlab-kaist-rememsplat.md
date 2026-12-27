---
name: "ReMemSplat"
genre: "3d-motion"
url: "https://github.com/cvlab-kaist/ReMemSplat"
repo: "cvlab-kaist/ReMemSplat"
flags: ["unverified"]
risk_notes: "READMEでは配布チェックポイントにDepth Anything 3 Giantの重みが含まれ、CC BY-NC 4.0（非商用）とされています。コードのApache-2.0とは条件が異なります。性能や再現性は独立に確認していません。"
stars: 42
forks: 3
open_issues: 1
size_kb: 300378
language: "Python"
created: "2026-12-01"
updated: "2026-12-15"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131418740617076851"]
fetched_at: "2026-12-27T16:33:53.364780+00:00"
---

# ReMemSplat

## 出来ること

- 公式READMEによると、長い画像系列をチャンク単位で処理し、3D Gaussian Splattingのマップを構築するフレームワークです。空間メモリで既存マップが不足または不正確な箇所に新しいGaussianを生成し、トークンメモリ検索とストリーミングrefinerを組み合わせる設計を説明しています。READMEには学習コード、姿勢付き系列の推論、事前学習済み重み、複数データセットでの長系列評価が記載されています。これらの性能・効果はREADME上の著者の説明です。

## 目的・背景

- READMEは、長い画像系列を独立したバッチごとに再構成するとチャンク間の干渉が生じる問題に対し、先行チャンクの情報を再利用しながら一貫したマップを作る目的を掲げています。

## 依存関係

- README記載の基本構成はPyTorch 2.6.0、CUDA 12.4、Python 3.10です。refinerを使う場合はReSplatと、そのpointops CUDA拡張も必要です。generator単体のrememsplat_noref設定ではReSplatは不要と説明されています。

## 実行条件

- READMEでは、姿勢付き系列をnerfstudio形式のtransforms.jsonで入力し、COLMAPから作る場合はns-process-dataを例示しています。推論例はscripts/infer.pyで、出力は標準的な3DGS gaussians.plyです。長系列向けに--novelty-render-views 4、1000ビュー超向けにrememsplat_refiner_long設定が案内されています。学習例には80 GB GPUが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入例に従い、Python 3.10のconda環境を作成し、PyTorch 2.6.0とtorchvision 0.21.0をCUDA 12.4向けに導入後、pip install -e . とDepth Anything 3をインストールします。事前学習済み重みはREADME記載のhf download honggyuAn/ReMemSplat --local-dir pretrained_weight で取得し、推論は python scripts/infer.py --transforms my_scene/transforms.json --output outputs/my_scene で実行します。重みの取得やコードの実行はこの候補精査では行っていません。

## 変更履歴

- 2026-12-27: 初回登録
