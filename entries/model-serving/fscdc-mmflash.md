---
name: "MMFlash"
genre: "model-serving"
url: "https://github.com/fscdc/MMFlash"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。高速化率は著者の報告であり、H200 1台・バッチサイズ1・greedy decodingなどの測定条件に依存する。"
repo: "fscdc/MMFlash"
stars: 56
forks: 1
open_issues: 0
size_kb: 16774
language: "Python"
created: "2026-11-12"
updated: "2026-11-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 8
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122544017854357908"]
fetched_at: "2026-12-22T14:10:00.935327+00:00"
---

# MMFlash

## 出来ること

- 視覚言語モデルの speculative decoding を高速化するドラフトを提供する。READMEによると、16トークンを一度に提案し、対象モデルがまとめて検証する。ドラフトは単独では動作せず、対応する対象モデルとの組み合わせが必要。

## 目的・背景

- 画像や動画をドラフト側で再エンコードせず、対象モデルの隠れ状態を利用する。著者はQwen3.5-4B/9Bで3.0倍、Qwen3.8-27Bで最大4.7倍の高速化を報告している。

## 依存関係

- 推論にはSGLangまたはvLLMを使用する。README記載の確認版はSGLang 0.5.23、vLLM 0.33.0。学習・ベンチマーク環境ではPython 3.11、SGLang 0.5.14へのパッチ、Mooncakeを使用する。

## 実行条件

- 対応する対象モデルと専用ドラフトを組み合わせる。モデルごとに起動設定が異なる。Qwen3.8-27BのSGLang運用ではGPUメモリに応じた設定変更がREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、vLLM 0.33.0をインストールし、`vllm serve Qwen/Qwen3.5-4B --dtype bfloat16 --max-model-len 32768 --attention-backend FLASH_ATTN --reasoning-parser qwen3 --speculative-config '{"method":"dflash","model":"FSCCS/Qwen3.5-4B-MMFlash","num_speculative_tokens":15}' --port 30000` で起動する。OpenAI互換エンドポイントにリクエストを送る。

## 変更履歴

- 2026-12-22: 初回登録
