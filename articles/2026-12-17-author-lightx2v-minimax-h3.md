---
name: "LightX2VのMiniMax H3動画編集：動きの転写・人物差し替え手順"
genre: "video-gen"
url: "https://make-profit.net/2026/12/17/genai-lab-218-lightx2v-minimax-h3-video-editing-dec-16-motion-transfer-animate-character-replacement-replace-fl2va-ref2va-hybrid-int8-pika-flex-1-0-character-swap-v1-5-six-lcm-steps-124-frame-windows/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "記事の著者は未実測と明記。記事中で参照するLightX2V README・設定JSON・skillの内容はこの記事経由の説明であり、本登録では別資料との照合をしていない。速度、VRAM要件、対象GPUでの実用性・再現性は記事に数値がなく未確認。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Phantom_202601/status/2134049882034077796"]
fetched_at: "2026-12-23T04:18:28.436817+00:00"
---

# LightX2VのMiniMax H3動画編集：動きの転写・人物差し替え手順

## テーマ

- LightX2Vに追加されたMiniMax H3の動画編集モードを紹介する記事。animateは写真の人物・服装・場所などを保ちながら動画の姿勢や動きを取り入れ、replaceは動画の場所・カメラ・演技などを保ちながら人物を参照画像の人物に差し替えるものとして説明されている。対象は駆動動画1本と参照画像1枚以上を使うref2av。

## 著者の主張

- 著者の説明では、記事が扱う構成はFL2VA+Ref2VAハイブリッドINT8を土台にPika Flex 1.0とCharacter Swap v1.5を組み合わせた6 step LCM。141フレームを超える動画は124フレームの窓を119フレームずつ進め、複数人物では画像を入力順に指定してプロンプト内のPicture番号と役を対応させる。window_promptsで窓ごとのプロンプトを渡す方法や、HTTPサーバーへの入力項目も記載されている。skillの説明として、プロンプトをsubject_definitions、summary、retention_analysis、detailed_description、overall_soundscape、non_diegetic_musicの6節で構成する手順も紹介されている。これらの機能・設定・効果の記述は記事著者による説明で、独立した動作確認結果ではない。

## 裏取り・注意点

- 著者は記事冒頭で未実測と明記し、速度・VRAMの数値も示していない。したがって特定PCでの実用性、生成品質、窓の継ぎ目の状態は未確認。記事の記述を手順の出典として掲載する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文：https://make-profit.net/2026/12/17/genai-lab-218-lightx2v-minimax-h3-video-editing-dec-16-motion-transfer-animate-character-replacement-replace-fl2va-ref2va-hybrid-int8-pika-flex-1-0-character-swap-v1-5-six-lcm-steps-124-frame-windows/

## 変更履歴

- 2026-12-23: 初回登録
