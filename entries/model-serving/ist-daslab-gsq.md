---
name: "GSQ (Gumbel-Softmax Quantization for LLMs)"
genre: "model-serving"
url: "https://github.com/IST-DASLab/GSQ"
repo: "IST-DASLab/GSQ"
flags: ["unverified"]
risk_notes: "README記載の精度・性能比較は作者側の評価報告であり、独立した再現や実機での動作は確認していない。"
stars: 190
forks: 23
open_issues: 6
size_kb: 1978
language: "Python"
created: "2026-05-12"
updated: "2026-07-11"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122239010013655240"]
fetched_at: "2026-12-21T18:10:03.008608+00:00"
---

# GSQ (Gumbel-Softmax Quantization for LLMs)

## 出来ること

- LLMの重みをレイヤー単位でポストトレーニング量子化する。READMEでは、Gumbel-Softmaxによる離散グリッド割り当ての最適化、量子化レイヤーの保存と再構成、GGUF K-Quant形式のチェックポイントの精緻化を説明している。READMEに記載された性能値は作者側の評価結果。

## 目的・背景

- READMEによると、2〜3 bit/parameterの量子化で、スカラー量子化の形式を維持しながら精度を高め、既存のINT推論カーネルやGGUF K-Quantの利用環境との互換性を保つことを目指す。

## 依存関係

- READMEでは、GPTQによる初期化、Lion optimizer、PyTorch系のモデル・量子化処理、保存時のsafetensorsおよびcompressed-tensors設定に言及している。全依存パッケージとバージョンの一覧は、提供されたREADME本文からは確認できない。

## 実行条件

- READMEではNVIDIA Hopper (H100, sm_90)でのテストを記載し、学習はL40S/Adaでも実行したと作者が報告している。vLLMでのサービングおよびlm-evalにはAmpereまたはHopper (sm ≥ 80)が必要と説明し、Ada (sm_89)では特定のcompressed-tensors WNA16 fused MoE経路に問題があるとしている。Qwen3.5-MoEにはtransformers >= 5.3が必要で、Kimi-K2.5とのバージョン競合があるとの記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された処理の流れは、(1) 各TransformerレイヤーをGPTQで初期化する（rtnもablationとして対応）、(2) 温度とlogit scaleを調整しながらGumbel-Softmaxで離散量子化割り当てを最適化する、(3) 完了したレイヤーをsafetensors shardとして保存しmeta deviceへ退避する、(4) save_model.pyでHugging Face互換チェックポイントに再構成する、というもの。具体的なコマンド一式は提供されたREADME本文では確認できない。

## 変更履歴

- 2026-12-22: 初回登録
