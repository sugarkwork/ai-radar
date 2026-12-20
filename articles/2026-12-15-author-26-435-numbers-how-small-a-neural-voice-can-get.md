---
name: "26,435 numbers: how small a neural voice can get"
genre: "tts-audio"
url: "https://ampixa.com/blog/26-435-numbers-how-small-a-neural-voice-can-get/"
published: "2026-12-15"
flags: []
type: "article"
added: "2026-12-20"
first_seen: "2026-12-20"
risk_notes: ""
sources: ["https://x.com/YTxscc4lOtBHTKy/status/2134632801068867890"]
fetched_at: "2026-12-20T22:06:37.316069+00:00"
---

# 26,435 numbers: how small a neural voice can get

## テーマ

- Ampixa LabsがsanoTTSの英語音声モデルを110,143から8,979パラメータまで縮小し、明瞭度と自然さの変化を調べた記事。26,435パラメータの配布音声 en-hfc-26k の利用方法も掲載。Pythonでは `pip install "sanotts[piper]"` の後、`sanotts say "I fit in fifty-three kilobytes." --voice en-hfc-26k -o tiny.wav` とする。

## 著者の主張

- 著者の測定では、未使用の英語200文で配布版26,435パラメータはWER 4.23%、UTMOS 3.69。110,143パラメータ版は3.89%、4.19。8,979パラメータ版のスペクトル包絡を参照信号に置換すると、UTMOSは2.60から4.10に改善したという。26 KBではなく、配布ファイルは約53 KB。QRに収まる8,979パラメータ版は別の縮小段階。

## 裏取り・注意点

- 記事と公式READMEにモデル名とPython手順の記載を確認。評価値は著者による報告。WERはQwen3-ASR、自然さはUTMOSによる自動評価で、人間による聴取評価は未実施。53 KBには英語の音素化器が含まれず、ブラウザー用espeak-ngのデータは記事によると11.6 MB。小型版では固有名詞の誤認識が報告されている。記事は学習コードや最適化手順を公開していない。実用性・再現性は未確認。QR版と26k版の性能を同一視しないこと。

対応言語: 対象のen-hfc-26k音声合成は英語。（出典: https://github.com/Ampixa/sanoTTS/blob/master/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 原記事：https://ampixa.com/blog/26-435-numbers-how-small-a-neural-voice-can-get/ （Ampixa Labs、2026-12-15）。公式README：https://github.com/Ampixa/sanoTTS/blob/master/README.md 。配布版の補足：https://github.com/Ampixa/sanoTTS/releases 。

## 変更履歴

- 2026-12-20: 初回登録
