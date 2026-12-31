---
name: "Google GNM Prediction：顔の画像・動画から3D頭部を推定し、OpenXRブレンドシェイプでリグを動かす手順"
genre: "article"
url: "https://vfx-desk.com/articles/google-gnm-prediction-from-imagevideo-to-usable-3d"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事のCPU処理時間の目安（24コアCPUで画像約5秒、縮小動画12フレーム約45秒）は記事の記載であり独立実測ではない。この記事と公式資料の確認だけでは、各環境での実用性・再現性は未確認。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/VFXDESK/status/2138092213469168098"]
fetched_at: "2026-12-31T08:56:47.412035+00:00"
---

# Google GNM Prediction：顔の画像・動画から3D頭部を推定し、OpenXRブレンドシェイプでリグを動かす手順

## テーマ

- Google GNM Predictionを使い、単眼の顔画像・動画から3D GNM Headを推定して、OpenXRの68個の表情ブレンドシェイプ、頭部姿勢、視線をキャラクターリグへ渡す手順を解説する記事。記事は、画像の特徴点推定、メッシュの初期推定、動画全体へのフィッティング、OpenXR変換の流れを紹介している。

## 著者の主張

- 記事によると、Python 3.12以降で実行でき、Colabでも試せる。OpenXR対応リグでは、68個の値を同名チャンネルに接続し、推定した頭・目の回転をボーンに適用する。動画のメッシュ重ね合わせには `fit_gnm_to_video.py` を使い、`--input` に動画を指定する。ブレンドシェイプ値やメッシュを保存する場合は、READMEのコード例を参考にPythonの保存処理を追加すると説明している。

## 裏取り・注意点

- Googleの公式ページと `google/GNM` のprediction READMEで、画像・動画向けのGLR/GMR/Fitter、68個のOpenXRブレンドシェイプへの変換、Blenderを含む対応リグ例、Python 3.12以降、動画例に必要なffmpeg、MitsubaのCPU描画に必要なLLVM（NVIDIA CUDA GPUを使う場合は不要）、Colab導線を確認した。公式READMEは推定パラメータを個人識別ではなく3D再構築・フィッティング・アニメーション向けとしている。記事にあるCPU速度は著者記載の目安で、独立実測として確認したものではない。実機での動作と、任意の既存リグへの接続結果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日・手順・著者による説明）：https://vfx-desk.com/articles/google-gnm-prediction-from-imagevideo-to-usable-3d
Google GNM Prediction公式ページ：https://google.github.io/GNM/prediction/
Google GNM Prediction README：https://github.com/google/GNM/blob/main/gnm/prediction/README.md

## 変更履歴

- 2026-12-31: 初回登録
