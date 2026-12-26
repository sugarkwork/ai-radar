---
name: "Qwen4-35B-A3B GSQ-RCO IQ3_XXSのOllama登録手順と実測記録"
genre: "model-serving"
url: "https://x.com/Phantom_202601/status/2132583199218012640"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "速度・GPUメモリ・ロード時間とSHA-256照合は記事著者の報告であり、今回の独立実測ではない。著者自身も速度比較は3問の範囲で、配布元の評価値を再現した精度比較ではないと記載。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132583199218012640"]
fetched_at: "2026-12-26T13:36:08.359312+00:00"
---

# Qwen4-35B-A3B GSQ-RCO IQ3_XXSのOllama登録手順と実測記録

## テーマ

- ISTA-DASLabのQwen4-35B-A3B GSQ-RCO IQ3_XXS版をOllamaへ登録する手順と、著者のRTX 5060 Ti 16GB×2環境での測定記録。記事では本体GGUFとn-gram表の2ファイル構成、Modelfileの指定、登録・起動コマンドを説明している。

## 著者の主張

- 記事著者は、Ollama 0.40での登録に `ollama create qwen4-gsq:35b-a3b-iq3xxs` を使い、起動は `ollama run qwen4-gsq:35b-a3b-iq3xxs` と記載。Modelfileでは2ファイルを置いたフォルダを `FROM` に指定し、`RENDERER qwen4`、`PARSER qwen4`、temperature 1、top_k 20、top_p 0.95を設定したという。著者の3問での測定値は77.1〜81.2 tok/s、GPUメモリ合計約14GB、初回ロード13.4秒。

## 裏取り・注意点

- ISTA-DASLabの配布元READMEはIQ3_XXSを3.25 bits/weight、サイズ15.54GBとし、本体GGUFとは別にBF16 n-gram表（40.96GB）を案内している。READMEにはn-gram表をモデルと同じ場所に所定の2番目のGGUF名で置く説明もある。記事の登録手順・測定値・ハッシュ一致は著者の報告として扱う。記事自身が、速度比較は3問の範囲で、配布元の品質評価を再現していないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・登録手順・著者の実測記録）: https://make-profit.net/2026/12/15/genai-lab-203-qwen4-35b-a3b-gsq-rco-iq3-xxs-ista-daslab-on-rtx-5060-ti-16gb-x2-ollama-77-1-to-81-2-tok-s-vs-q4-k-m-44-2-to-72-4-vram-14gb-vs-23gb-3-25-bit-per-weight-per-tensor-precision-n-gram-table/
配布元README: https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF

## 変更履歴

- 2026-12-26: 初回登録
