---
name: "Qwen4-35B-A3B-Uncensored-HauhauCS-Balanced"
genre: "other"
url: "https://huggingface.co/HauhauCS/Qwen4-35B-A3B-Uncensored-HauhauCS-Balanced"
model: "HauhauCS/Qwen4-35B-A3B-Uncensored-HauhauCS-Balanced"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "拒否率や速度向上は作者の報告。利用環境ごとの速度向上幅は不明。コンテキスト長によってメモリ消費が増える。"
downloads: 1020662
likes: 309
created: "2026-12-15"
updated: "2026-12-15"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133443585278120249"]
fetched_at: "2026-12-25T06:41:26Z"
---

# Qwen4-35B-A3B-Uncensored-HauhauCS-Balanced

## 出来ること

- Qwen4-35B-A3Bを基にしたGGUF形式のモデル。作者は文章生成、推論、エージェント型コーディング、画像入力に対応すると説明している。画像入力には別売ではなく別ファイルのF16プロジェクターを使用する。

## 目的・背景

- HauhauCSが拒否応答の挙動を調整したBalanced版。作者は長文処理やコーディング用途を想定している。拒否率や品質に関する記述は作者の評価に基づく。

## 収録ファイル

- モデルカードにQ8_K_P、Q6_K_P、Q5_K_P、Q4_K_P、IQ4_XS、Q3_K_P、IQ3_M、IQ3_XS、Q2_K_P、IQ2_Mのサイズ表がある。例としてQ4_K_Pは44.17 GB、IQ2_Mは34.08 GB。画像入力用F16プロジェクターは899 MB。

## 実行条件

- 作者はQwen4とMTPに対応した新しいllama.cppを推奨。LM Studio、Jan、KoboldCppなどの互換性は同梱のllama.cppの版に依存する。ネイティブ最大コンテキストはカード上で1,048,576トークン。必要メモリは量子化方式とコンテキスト長に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対応版のllama.cppでGGUFを指定し、チャットテンプレートには --jinja を使用する。画像入力時は --mmproj でF16プロジェクターを指定する。推論モードの推奨値は temperature=1.0、top_p=0.95、top_k=20。非推論モードは temperature=0.7、top_p=0.80、top_k=20。カードにはMTP設定や推論モード無効化の例もある。

## 変更履歴

- 2026-12-25: 初回登録
