---
name: "MoGe-3 ViT-G/14"
genre: "3d-motion"
url: "https://huggingface.co/microsoft/moge-3-vitg"
model: "microsoft/moge-3-vitg"
license: "cc-by-nc-sa-4.0"
downloads: 0
likes: 17
created: "2026-12-11"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "重みはCC BY-NC-SA 4.0で、非商用・表示・継承の条件がある。学習データに含まれる一部データセットには個別の非商用または研究限定条件があるため、利用前に各条件を確認すること。モデルの実用性と再現性は独立確認していない。"
type: "model"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/HuggingPapers/status/2133707053235405007"]
fetched_at: "2026-12-18T08:14:44.207175+00:00"
---

# MoGe-3 ViT-G/14

## 出来ること

- Microsoftのモデルカードと公式リポジトリは、単一画像からメトリック深度マップ、3Dポイントマップ、法線マップ、カメラ視野角を推定すると説明している。公式リポジトリでは出力にカメラ内部パラメータと有効画素マスクも含まれる。これらは公式資料の機能説明であり、本登録で実機検証した結果ではない。

## 目的・背景

- MoGe-3は、単眼画像から細部を含む幾何情報を推定する研究モデル。公式プロジェクトページはSelf-Guided Sparse Volumetric Refinementによる細部改善を説明している。性能上の説明は作者側の記述であり、独立評価として扱わない。

## 収録ファイル

- 対象はMicrosoftのHugging Faceリポジトリ microsoft/moge-3-vitg の事前学習済み重み。モデルカードによると、ソースコードはMITライセンス（DINOv2モジュールはApache 2.0）、重みはCC BY-NC-SA 4.0。リポジトリの重みライセンスをコードのライセンスと混同しないこと。

## 実行条件

- 公式リポジトリはPython 3.10以降を要求し、依存関係はpyproject.tomlに記載。MoGe-3はTriton上のFlexGEMMに依存するためmacOSは非対応と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式リポジトリの手順は、リポジトリを取得し、uv（推奨）またはpipで依存関係を導入して利用するもの。詳しい利用例は公式READMEのUsageおよびMoGeModel.infer()の説明を参照。ここでは実行していない。

## 変更履歴

- 2026-12-18: 初回登録
