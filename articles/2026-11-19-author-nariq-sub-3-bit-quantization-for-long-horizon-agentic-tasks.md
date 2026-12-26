---
name: "NariQ: Sub-3-Bit Quantization for Long-Horizon Agentic Tasks"
genre: "article"
url: "https://arxiv.org/abs/2611.26157"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "結果の独立再現は確認していない。評価はQwen3.8-27Bを対象とし、DeepSWEではClaude Codeで各タスク1回、他方式との比較は異なるハーネスの公開結果を使用。著者は複数モデル・ハーネスでの評価を今後の課題としている。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/SJRonanMD/status/2123893647619846310"]
fetched_at: "2026-12-26T04:44:08.914430+00:00"
---

# NariQ: Sub-3-Bit Quantization for Long-Horizon Agentic Tasks

## テーマ

- Qwen3.8-27B向けの2.0、2.5、3.0 bits-per-weight量子化手法NariQを扱う論文。BF16モデルがエージェント作業中に生成したトークンを中心に較正し、長いツール利用タスクでの性能維持を目指す。

## 著者の主張

- 著者は、3.0および2.5 bpw版がDeepSWEとTerminal BenchでBF16と同程度だったと報告。DeepSWEの完了タスク数はBF16が44、3.0 bpwが47、2.5 bpwが46。2.0 bpw版は33タスクで、BF16よりスコアが7.3ポイント低い。論文では、損失計算の対象をモデル自身が生成したトークンに絞ること、モジュールごとの損失推定によるビット幅配分、出力層の頻度帯別量子化、較正データを使ったスケール調整を説明している。

## 裏取り・注意点

- 上記は論文に掲載された著者側の評価結果で、独立実測ではない。DeepSWEはClaude Codeを使い各タスク1回で評価。比較対象のUnsloth公開値はmini-swe-agent等の別ハーネスで得られたもので、論文もハーネス差が残ると明記している。推論速度はRTX PRO 6000上の著者側llama.cpp forkでの報告値。forkはSM120世代向けに調整され、他GPUでは遅く、Ampereより古いGPUではCPUにフォールバックすると論文にある。KV cacheとactivationの量子化は今後の課題としており、16GB GPUでの長文脈利用が実現済みとは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Doyeob (Toby) Kim, “NariQ: Sub-3-Bit Quantization for Long-Horizon Agentic Tasks,” arXiv:2611.26157v1。論文本文に手法、ベンチマーク設定、結果、制約を掲載。

## 変更履歴

- 2026-12-26: 初回登録
