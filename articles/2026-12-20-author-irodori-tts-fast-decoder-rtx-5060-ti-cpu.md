---
name: "Irodori-TTS Fast-Decoder の RTX 5060 Ti・CPU 実測と導入時の注意"
genre: "tts-audio"
url: "https://make-profit.net/2026/12/20/genai-lab-239-irodori-tts-fast-decoder-measured-rtx-5060-ti-16gb-gpu-decode-0-14s-to-0-04s-total-0-51s-to-0-39s-cpu-decode-3-77s-to-0-10s-i7-11700k-vram-7232-to-6128-mib-24khz-transcription-exact-matc/"
published: "2026-12-20"
flags: ["unverified"]
risk_notes: "記事の測定値と文字起こし一致は著者報告。独立した再測定や音質評価は未確認。元デコーダのパラメータ数は記事の読み込み部品全体と公式のデコーダ単体で集計範囲が異なり、差の内訳は不明。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2134543962346230060"]
fetched_at: "2026-12-21T07:39:00.397586+00:00"
---

# Irodori-TTS Fast-Decoder の RTX 5060 Ti・CPU 実測と導入時の注意

## テーマ

- Irodori-TTS の音声復号に Fast-Decoder を使った比較測定記事。GPU・CPU の復号時間、メモリ使用量、文字起こし結果、旧版での読み込み失敗と環境更新を扱う。

## 著者の主張

- RTX 5060 Ti 16GB で復号約0.14秒から0.04秒、全体約0.51秒から0.39秒、GPU最大使用量7,232から6,128 MiB。CPUはi7-11700Kの8スレッドで復号約3.77秒から0.10秒。生成音声10本の文字起こしが一致したと報告。旧コミット671c62bではmetadataのKeyErrorが発生し、883a3aeの別環境で測定した。

## 裏取り・注意点

- 公式推論文書では --codec-repo Aratako/Semantic-DACVAE-Japanese-32dim-Fast-Decoder を指定する例がある。Fast版は24kHz出力で12kHzを超える成分を持たず、サンプリング処理は変わらない。全体の短縮率は復号の占める割合に依存する。記事では初回GPU復号はFast版の方が遅い。CPU測定でも生成部分はGPUを使用。文字起こし一致だけでは音質の同等性は判断できない。公式READMEはPython 3.12以上とuvを案内し、CUDA 12.8のLinux/Windows向けには uv sync --extra cu128、実行時には uv run --no-sync を指定する。

対応言語: Irodori-TTS v5 は日本語音声合成モデル。（出典: https://arxiv.org/abs/2612.20156）
日本語対応: v5の日本語テキスト音声合成。（出典: https://arxiv.org/abs/2612.20156）

## 出典

- 生成AI実験室の生成AI研究室(239)（2026-12-20）。公式照合先は Aratako/Irodori-TTS の README と docs/inference.md。記事の測定結果は記事著者による報告。

## 変更履歴

- 2026-12-22: 初回登録
