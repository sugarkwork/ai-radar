---
name: "New RF-DETR Sizes: Atto, Femto, and Pico"
genre: "article"
url: "https://roboflow.com/blog/rf-detr-atto-femto-pico-edge"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "性能値と12カメラ構成での追跡結果はRoboflowの記事内の報告で、ここでは独立に再測定していない。記事の記載条件や自分のデータ・機器での結果と区別して参照すること。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/tokufxug/status/2131214071601230302"]
fetched_at: "2026-12-27T21:36:43.236217+00:00"
---

# New RF-DETR Sizes: Atto, Femto, and Pico

## テーマ

- RF-DETRの小型モデルAtto、Femto、Picoの速度と精度を、Jetson、スマートフォン、Raspberry Pi 5などの実行環境ごとに紹介する記事。

## 著者の主張

- 著者は、小型モデルは精度の一部を速度と引き換えにし、複数カメラの処理やアクセラレータのない機器で使いやすいと説明している。記事内の例では、Jetson Orin Nano Superで12ストリームを処理した際、Attoは各ストリーム約30 FPS、Nanoは約11.7 FPSと報告。また、対象物が小さい場合はFemtoまたはPicoから試し、自分のデータで評価するよう案内している。導入例として `pip install "rfdetr[plus]"` を掲載。

## 裏取り・注意点

- 速度・精度の表と追跡結果は記事に記された測定・実験報告であり、独立した再現確認ではない。記事は比較条件として、GPU/NPUの一部はTensorRT FP16・batch 1、CPUの一部は各ランタイムと端末を明記している。異なる機器やデータセットでは結果が変わり得るため、記事の推奨も著者の説明として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Roboflow公式記事。モデルサイズ別ベンチマーク、12カメラ追跡例、環境に応じた選択指針と導入コマンドを記載。

## 変更履歴

- 2026-12-27: 初回登録
