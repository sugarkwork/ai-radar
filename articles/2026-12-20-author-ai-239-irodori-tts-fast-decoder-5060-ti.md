---
name: "生成AI研究室(239) Irodori-TTS の Fast-Decoder を 5060 Ti で当方実測"
genre: "tts-audio"
url: "https://x.com/Phantom_202601/status/2134544953640620320"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は当方では未確認。速度と文字起こしの一致は記事著者の報告。安全確認も著者による限定的な調査。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2134544953640620320"]
fetched_at: "2026-12-21T07:37:29.109148+00:00"
---

# 生成AI研究室(239) Irodori-TTS の Fast-Decoder を 5060 Ti で当方実測

## テーマ

- Irodori-TTS の Fast-Decoder を GPU・CPU で比較し、旧環境での読み込み失敗と切り替え方法を報告した記事。

## 著者の主張

- RTX 5060 Ti 16GB で復号が約0.14秒から0.04秒、生成全体が約0.51秒から0.39秒になったと報告。i7-11700Kの8スレッドでは復号が約3.77秒から0.10秒。比較した10本の文字起こしは一致したという。CPU復号では codec_device="cpu" を指定。旧環境671c62bでは metadata エラーが発生し、883a3ae の別環境で測定したとしている。

## 裏取り・注意点

- 公式推論ガイドは --codec-repo Aratako/Semantic-DACVAE-Japanese-32dim-Fast-Decoder と24kHz出力を説明している。883a3ae は Fast Decoder 対応追加のコミット。現在の公式ガイドと記事当時の版には差があり得る。記事の測定値は著者の環境に限られ、初回GPU復号は遅かったとされる。文字起こしの一致は音質の同等性を保証しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事：https://make-profit.net/2026/12/20/genai-lab-239-irodori-tts-fast-decoder-measured-rtx-5060-ti-16gb-gpu-decode-0-14s-to-0-04s-total-0-51s-to-0-39s-cpu-decode-3-77s-to-0-10s-i7-11700k-vram-7232-to-6128-mib-24khz-transcription-exact-matc/ 
公式推論ガイド：https://github.com/Aratako/Irodori-TTS/blob/main/docs/inference.md
対応追加：https://github.com/Aratako/Irodori-TTS/commit/883a3ae

## 変更履歴

- 2026-12-22: 初回登録
