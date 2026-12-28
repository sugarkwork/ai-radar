---
name: "Nano Banana 3で作った雨の路地写真をthree.jsで再照明する技術メモ"
genre: "article"
url: "https://x.com/KanaWorks_AI/status/2130907191117062567"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "記載された画質差（元画像との0/255、消灯画像との差±1/255）やOpenCVとの位置ずれ比較、Nano Banana編集時の3〜5%の暗化などは投稿者の説明であり、独立実測としては確認していない。three.js公式資料もWebGPURendererは実験的状態で、アプリやシーンにより未対応機能があり得るとしている。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KanaWorks_AI/status/2130907191117062567"]
fetched_at: "2026-12-28T04:28:26.471195+00:00"
---

# Nano Banana 3で作った雨の路地写真をthree.jsで再照明する技術メモ

## テーマ

- AI生成した雨上がりの路地写真を基に、灯りごとの点灯・消灯、追加ライト、雨・霧、写真風と防犯カメラ風の画面効果をthree.js（WebGPU）で扱う制作手順。

## 著者の主張

- 作者は、Gemini（Nano Banana 3）で作った2720×1530の写真と、灯りを一つずつ消した画像6枚、法線マップ、深度マップを使い、three.js r181（WebGPURenderer + TSL）でリアルタイム描画したと説明している。投稿には、画像の位置合わせに`skimage.registration.phase_cross_correlation(upsample_factor=50)`を使うこと、編集で生じる全体の暗化を灯りの当たらない領域のピクセル比中央値で補正すること、点状ノイズを連結成分ごとのエネルギー比で除去することが記されている。灯りレイヤーの差分式、Reinhard変換（K=0.97）、深度に基づく光とコンタクトシャドウ、8層の雨、霧、カメラ効果、固定タイムステップでの30fps・1080p書き出しも作者の記載。

## 裏取り・注意点

- three.js公式ガイドは、WebGPURendererがTSLをサポートし、WebGPU非対応時にはWebGL 2へフォールバックできること、初期化が非同期であること、現時点で実験的状態であることを説明している。scikit-image公式APIは、phase_cross_correlationがDFTの局所アップサンプリングでサブピクセル位置合わせを行い、upsample_factor=50では理論上1/50ピクセル単位の登録精度を指定することを説明している。投稿記載の具体的な画質数値や暗化率、各エフェクトの実機動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 作者本人の投稿本文（入力済み内容）: https://x.com/KanaWorks_AI/status/2130907191117062567
three.js公式WebGPURendererガイド: https://threejs.org/manual/pages/webgpurenderer.html
scikit-image公式phase_cross_correlation API: https://scikit-image.org/docs/stable/api/skimage.registration.html

## 変更履歴

- 2026-12-28: 初回登録
