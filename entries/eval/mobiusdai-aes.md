---
name: "Adaptive Entropy-Sparing for Efficient Reasoning"
genre: "eval"
url: "https://github.com/MobiusDai/AES"
flags: ["unverified"]
risk_notes: "ライセンスは不明。推論・評価の実機動作と効率改善の再現性は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "MobiusDai/AES"
stars: 2
forks: 0
open_issues: 0
size_kb: 887
language: "Python"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2134119780353184038"]
fetched_at: "2026-12-22T15:04:14.230255+00:00"
---

# Adaptive Entropy-Sparing for Efficient Reasoning

## 出来ること

- AES-1.5Bによる推論とAES-7Bなどのチェックポイントを使った数学ベンチマーク評価の手順を提供する。READMEによると、AESはGRPO学習時に正解応答のうち最短のものを基準にし、長い正解応答の超過部分にある高エントロピートークンを選択的にペナルティ対象とする。

## 目的・背景

- 著者は推論中の冗長な検証やバックトラッキングを課題として挙げている。AESは必要な推論へのペナルティを抑えることを目的とする。改善幅は添付READMEの本文からは確認できない。

## 依存関係

- READMEのインストール対象は vllm、transformers、datasets、sympy、math-verify、latex2sympy2-extended。バージョン指定はない。

## 実行条件

- 推論例は max_model_len=8192、max_tokens=4096。評価例はGPUグループを指定する。必要なGPUメモリ、対応OS、ライセンス条件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い `pip install vllm transformers datasets sympy math-verify latex2sympy2-extended` を実行する。推論には `vllm.LLM` で `jerryjiang-hit/AES-1.5B` を読み込み、`evaluate.prompts.render_prompt` と `SamplingParams(temperature=0.6, top_p=0.95, max_tokens=4096)` を使用する。評価例は `python -m evaluate --checkpoint jerryjiang-hit/AES-7B --dataset MATH-500:4 --dataset AIME24:16 --gpu-groups 0 1`。

## 変更履歴

- 2026-12-22: 初回登録
