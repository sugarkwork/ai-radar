---
name: "DeepSeek V4.1 Flash Coding GGUF"
genre: "coding-agent"
url: "https://huggingface.co/nace-ai/DeepSeek-V4.1-Flash-Coding-GGUF"
flags: ["unverified"]
risk_notes: "配布者は48 GB Macでの実行を報告しているが、主重みとEngram表の合計は182.4 GB。必要RAM、ディスク配置、速度の条件はカードでは明確でない。カード本文の763BとHF表示の291Bの関係も明示されていない。評価結果は配布者の報告。"
model: "nace-ai/DeepSeek-V4.1-Flash-Coding-GGUF"
downloads: 38292
likes: 29
created: "2026-11-18"
updated: "2026-11-20"
license: "mit"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2123568057079463952"]
fetched_at: "2026-12-25T07:37:00Z"
---

# DeepSeek V4.1 Flash Coding GGUF

## 出来ること

- コード生成やリポジトリ修正などのエージェント作業を想定したGGUF量子化モデル。配布者はコードに使われるエキスパートの選別と層ごとの混合精度を採用したと説明している。

## 目的・背景

- コード作業のデータを量子化の調整に用いる。配布者の報告ではLiveCodeBench v6で38問中37問を解き、Q8参照とのコード上のKLは0.140だった。独立評価は確認していない。

## 収録ファイル

- モデルカードによると、主重みは71.8 GB、engram/内のEngram表は110.6 GB。実行例はIQ1_S-200Eの主重みとIQ4_NLのEngram表を指定する。

## 実行条件

- モデルカードはllama.cppのllama-serverを指定。Engram表を指定する--ple引数を利用できる実装が必要。推奨設定はコンテキスト32768、temperatureとtop_pがともに1.0。MIT表記。対応OSの網羅的な条件や必要RAMは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順では `hf download nace-ai/DeepSeek-V4.1-Flash-Coding-GGUF --local-dir coding` で取得し、llama-serverに `-m coding/DeepSeek-V4.1-Flash-1017-Coding-IQ1_S-200E.gguf` と `--ple coding/engram/DeepSeek-V4.1-Flash-1017-engram-IQ4_NL.gguf_file -c 32768` を指定する。

## 変更履歴

- 2026-12-25: 初回登録
