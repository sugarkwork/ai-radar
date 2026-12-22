---
name: "生成AI研究室(232) Irodori-TTS Fast-Decoder の比較と導入条件"
genre: "tts-audio"
url: "https://make-profit.net/2026/12/20/genai-lab-232-aratako-semantic-dacvae-japanese-32dim-fast-decoder-dec-19-irodori-tts-drop-in-decoder-9-2m-vs-65-3m-params-24khz-mit-jvs-dcer-0-37-pct-cpu-1-thread-5s-audio-8307ms-to-61-8ms-gpu-h200-5s/"
published: "2026-12-20"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2134425491096637826"]
fetched_at: "2026-12-21T15:00:03.098282+00:00"
---

# 生成AI研究室(232) Irodori-TTS Fast-Decoder の比較と導入条件

## テーマ

- Irodori-TTS の音声復号を軽量化する Fast-Decoder の切替方法と、速度・メモリ・音質の評価を紹介する記事。公式文書では infer.py の --codec-repo に Aratako/Semantic-DACVAE-Japanese-32dim-Fast-Decoder を指定する。出力は24kHzとなる。

## 著者の主張

- 記事は Aratako の公表値として、5秒の音声の復号が Xeon・CPU 1スレッドで8307msから61.8ms、H200で8.3msから3.7ms、ピークVRAMが1086MiBから80MiBになったと紹介する。JVS 3000発話のdCERは双方0.37%、PESQ-WBは元の3.454から3.280と報告。著者は別記事(239)での測定も追記している。

## 裏取り・注意点

- 公式推論文書は同じエンコーダと潜在表現の互換性、9.2Mパラメータ、24kHz出力を説明している。高速化の数値は復号単体の作者計測であり、合成全体の速度向上を保証しない。記事によれば品質指標は8kHz超の差を反映しない。公式文書はリミッターがなく16bit保存時にクリップする可能性も説明する。記事の追記では旧環境671c62bで読み込めず883a3aeが必要だったと報告。今回の実用性・再現性は未確認（unverified）。モデル配布ページは取得できず、MIT表記は記事の記述として扱う。

対応言語: Irodori-TTS は日本語音声合成モデルとして公式READMEに記載。（出典: https://github.com/Aratako/Irodori-TTS/blob/main/README.md）
日本語対応: Irodori-TTS の日本語テキスト音声合成。Fast-Decoder は生成済み潜在表現を音声に復号する。（出典: https://github.com/Aratako/Irodori-TTS/blob/main/README.md）

## 出典

- 元記事 https://make-profit.net/2026/12/20/genai-lab-232-aratako-semantic-dacvae-japanese-32dim-fast-decoder-dec-19-irodori-tts-drop-in-decoder-9-2m-vs-65-3m-params-24khz-mit-jvs-dcer-0-37-pct-cpu-1-thread-5s-audio-8307ms-to-61-8ms-gpu-h200-5s/ ｜公式推論文書 https://github.com/Aratako/Irodori-TTS/blob/main/docs/inference.md ｜公式README https://github.com/Aratako/Irodori-TTS/blob/main/README.md

## 変更履歴

- 2026-12-22: 初回登録
