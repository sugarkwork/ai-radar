---
name: "DriveRender — Geometry-Grounded Few-Step Generative Rendering for Driving Scenes"
genre: "link-inspiration"
url: "https://xujiayi777.github.io/DriveRender/"
pricing: "unknown"
pricing_detail: "ページ上に料金情報の記載を確認できず。"
signup_required: false
flags: ["unverified"]
risk_notes: "品質・速度や長時間の一貫性に関する説明は著者らの資料およびデモに基づく報告で、独立実測ではない。RealityViewは大規模データで未学習の初期プレビューと明記されている。READMEによると実行にはBF16対応NVIDIA GPUが必要。コードはApache-2.0だが、モデル重み・データセットは各々の条件に従うため、コードのライセンスをそれらへ適用できない。"
type: "link"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131932123019763957"]
fetched_at: "2026-12-27T00:00:00Z"
---

# DriveRender — Geometry-Grounded Few-Step Generative Rendering for Driving Scenes

## 目的

- 記録済みの走行映像から、指定した別のカメラ軌道に沿う新しい視点の走行映像を生成する研究プロジェクト。自動運転シミュレーション向けの新規視点合成を扱う。

## 何ができるか

- プロジェクトページでは、入力映像と生成ビュー、カメラ経路を並べた大きな横方向移動の例や、車線変更後に維持・復帰する長時間例を掲載。著者らは、点群の投影で幾何を導き、参照フレームで外観を補い、生成ウィンドウ当たり1・2・4回のdenoisingで描画すると説明している。1.3Bモデルは高速寄り、14Bモデルは画質寄りという比較も掲載されている。GitHub READMEには推論コード・重みの配布、セットアップおよび実行例がある。README記載の実行要件はPython 3.12、BF16対応NVIDIA GPUで、PyTorch 2.10/CUDA 12.8をテストしたとのこと。短い試行用のRealityView例もあるが、同機能は大規模データで未学習の初期プレビューとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- プロジェクトページに料金の記載なし。

## 登録の要否

- プロジェクトページの閲覧に登録は不要。GitHub READMEはコード・モデル重みを公開済みと告知している。

## 変更履歴

- 2026-12-27: 初回登録
