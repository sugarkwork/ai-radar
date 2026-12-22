---
name: "Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters"
genre: "tts-audio"
url: "https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ahab_developer/status/2134533803297390652"]
fetched_at: "2026-12-21T08:05:50.133341+00:00"
---

# Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters

## テーマ

- Nemotron 3.5 Transcribe でアラビア語音声を文字起こしする際の指示言語の比較。著者は音声の前にユーザーメッセージとしてアラビア語指示を置き、自分の音声サンプルで英語指示と比較する手順を示している。

## 著者の主張

- 著者の測定では、SADA の WER が 11.28 ポイント低下した。英語指示の内容をアラビア語に訳した場合も WER は 46.08% だった。比較時はモデル、音声、デコード設定、採点器を固定する。記事掲載の指示は「فرّغ هذا التسجيل الصوتي كما نُطق حرفياً، باللهجة العربية المنطوقة (فصحى أو عامية)، بالحروف العربية. لا تترجم ولا تصحح الكلام. أخرج النص فقط.」

## 裏取り・注意点

- 公式記事で比較条件と結果を確認。著者の実測であり、独立した再現確認は未実施。対応する推論条件は BF16、vLLM 0.32.0、16 kHz、temperature 0、reasoning 無効。6 データセットの比較は英語とアラビア語で実行環境が異なる。非アラビア文字をデコード時に禁止した実験では WER が悪化したと報告されている。日本語への効果はこの記事では不明。

対応言語: 記事の比較対象はアラビア語音声の文字起こし。モデルカードはモデル全体の文字起こし対応を40言語と説明している。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- NVIDIA 公式記事 https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts （2026-12-18 公開）。モデルカード https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B

## 変更履歴

- 2026-12-22: 初回登録
