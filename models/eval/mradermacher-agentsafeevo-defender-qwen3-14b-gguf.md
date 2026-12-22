---
name: "AgentSafeEvo-Defender-Qwen3-14B-GGUF"
genre: "eval"
url: "https://huggingface.co/mradermacher/AgentSafeEvo-Defender-Qwen3-14B-GGUF"
model: "mradermacher/AgentSafeEvo-Defender-Qwen3-14B-GGUF"
license: "不明"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。安全性評価の性能や防御効果は配布カードから確認できず、ライセンスも対象配布ページでは明示を確認できなかった。"
downloads: 2988
likes: 0
created: "2026-12-18"
updated: "2026-12-18"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/rS_alonewolf/status/2134177913541173340"]
fetched_at: "2026-12-22T12:52:00+00:00"
---

# AgentSafeEvo-Defender-Qwen3-14B-GGUF

## 出来ること

- Qwen3系のAgentSafeEvo-DefenderをGGUF形式で利用するための量子化版。配布者はllama.cppによるローカル推論とOpenAI互換サーバーの起動例を掲載している。防御性能は独立検証していない。

## 目的・背景

- 配布者はlalalamdbf/AgentSafeEvo-Defender-Qwen3-14Bの静的量子化版と説明している。モデルカードにはagent-safety、tool-use、GRPOのタグがある。

## 収録ファイル

- Q2_K、Q3_K_S、Q3_K_M、Q3_K_L、IQ4_XS、Q4_K_S、Q4_K_M、Q5_K_S、Q5_K_M、Q6_K、Q8_0を掲載。配布者はQ4_K_Mを推奨例に挙げている。

## 実行条件

- 配布カードにllama.cppのmacOS・Linux・Windows向け手順、Docker Model Runnerの例がある。必要RAM・VRAMの最低量は明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppを用意し、配布カードにある `llama cli -hf mradermacher/AgentSafeEvo-Defender-Qwen3-14B-GGUF:Q4_K_M` で対話推論を起動する。サーバー用途では `llama serve -hf mradermacher/AgentSafeEvo-Defender-Qwen3-14B-GGUF:Q4_K_M` を使用する。

## 変更履歴

- 2026-12-22: 初回登録
