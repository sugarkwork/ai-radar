---
name: "DeNA、日本語TTS「Irodori-TTS」の蒸留モデルを公開。最大7.4倍高速化"
genre: "article"
url: "https://pc.watch.impress.co.jp/docs/news/2165629.html"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/pc_watch/status/2133420444938330367"]
fetched_at: "2026-12-25T07:44:57.099543+00:00"
---

# DeNA、日本語TTS「Irodori-TTS」の蒸留モデルを公開。最大7.4倍高速化

## テーマ

- DeNAが公開した日本語音声合成モデルIrodori-TTS v4.1-Small／v5-Smallの2・4ステップ蒸留版。参照音声や声・話し方のテキスト指定を利用できる。

## 著者の主張

- PC Watchは、PDDによる4ステップ蒸留と、その追加蒸留による2ステップ版を紹介。DeNAの測定では、v5の40ステップ教師モデルに対し4ステップ版が3.8～5.6倍、2ステップ版が4.5～7.4倍高速だった。別の蒸留デコーダーとの組み合わせではv4.1で最大11.7倍と報告している。

## 裏取り・注意点

- DeNAの技術記事ではRTX 6000 Ada・PyTorchを使用し、約5・13・28秒の音声について各8文×3シードの生成時間中央値を測定。v5の読み誤り率は教師4.53%、PDD4が4.57%、PDD2が4.70%で、話者類似度は順に0.680、0.668、0.660。高速化と品質の関係は条件に依存する。モデルカードには上流ランタイムの出力層とサンプラーを読み込み前に差し替える手順がある。数値はDeNAの報告であり、独立実測ではない。

対応言語: 日本語。Irodori-TTSの音声合成。（出典: https://engineering.dena.com/blog/2026/12/irodori-tts-pdd-distillation/）
日本語対応: 日本語TTS。v5-Small PDD 2ステップ版のモデルカードにも日本語（ja）を指定。（出典: https://huggingface.co/dena-ai/Irodori-TTS-v5-Small-PDD-2step/blob/main/README.md）

## 出典

- PC Watchの元記事：https://pc.watch.impress.co.jp/docs/news/2165629.html
DeNAの技術記事：https://engineering.dena.com/blog/2026/12/irodori-tts-pdd-distillation/
v5・2ステップ版モデルカード：https://huggingface.co/dena-ai/Irodori-TTS-v5-Small-PDD-2step

## 変更履歴

- 2026-12-25: 初回登録
