---
name: "YuzuMarker Font Detection — Safetensors変換版"
genre: "other"
url: "https://huggingface.co/mayocream/yuzumarker-fontdetection"
model: "mayocream/yuzumarker-fontdetection"
license: "mit"
flags: ["unverified"]
risk_notes: "このチェックポイント自体の認識精度は報告されておらず、実画像での評価も未実施とモデルカードに記載されています。上流READMEの精度値は別チェックポイントの合成テストデータでの結果です。"
downloads: 247
likes: 2
created: "2026-11-26"
updated: "2026-11-26"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/tori29umai/status/2135679463161778325"]
fetched_at: "2026-12-24T06:07:49Z"
---

# YuzuMarker Font Detection — Safetensors変換版

## 出来ること

- モデルカードによると、文字領域のRGB画像を入力し、6,150種のフォント分類、文字方向（左から右／上から下）、文字色・サイズ・縁取り幅・行間・角度などを出力します。入力画像はアスペクト比を保たず512×512に変形する仕様です。

## 目的・背景

- CJK（中国語・日本語・韓国語）の文字画像からフォントを認識し、スタイル情報を推定するモデルです。このページの配布物は上流モデルの非公式Safetensors変換版です。

## 収録ファイル

- モデルカードには `model.safetensors`、フォント分類インデックスと学習フォント情報を含む `fonts.json`、前処理・出力仕様の `config.json`、フォント分類補助情報の `kernels.json`、`LICENSE` が記載されています。学習フォント自体は同ページに含まれません。

## 実行条件

- モデルカードはSafetensors形式、ResNet-50構成、36.2Mパラメータと記載しています。モデル単体の具体的な推論環境や必要依存関係は同ページで確認できません。上流READMEはPyTorch 2.0と `torch.compile` を使ったデモ実行に触れていますが、これは上流実装の説明であり、この変換版での実行確認を示すものではありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにある前処理仕様に従い、文字周辺を切り出したRGB画像を512×512へ変形し、画素値を0〜1にスケールして入力します。上流READMEにはデモ起動方法もありますが、依存条件や変換版での動作はこの配布ページから確認できません。実用・再現性は未確認です。

## 変更履歴

- 2026-12-24: 初回登録
