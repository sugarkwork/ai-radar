---
name: "omp-lora"
genre: "coding-agent"
url: "https://github.com/wolfiesch/omp-lora"
repo: "wolfiesch/omp-lora"
license: "MIT"
stars: 29
language: "Python"
created: "2026-12-06"
updated: "2026-12-09"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 6344
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク結果は作者の報告で、独立検証は未確認。READMEは対象モデルのライセンスをApache-2.0と記載するが、ベースモデル自体の利用条件はこのREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132732596064792720"]
fetched_at: "2026-12-26T12:20:01.871108+00:00"
---

# omp-lora

## 出来ること

- Qwen4-35B-A3B用のcoding-agent LoRAと対応するMTP speculative-decoding draft headを提供し、stock oh-my-piでの利用を想定する。READMEにはllama.cppでモデル、LoRA、draft headを指定してllama-serverを起動するQuickstartがある。READMEが報告するSWE-bench Verifiedの結果は作者の評価値であり、独立実測ではない。

## 目的・背景

- oh-my-pi向けにモデルを適応し、投機デコード用draft headも適応させることを目的とする。READMEは、500課題・600秒制限の評価でadapterが372/500、baseが299/500を解決したと報告している。作者の説明では、この条件での差の多くは速度による。

## 依存関係

- Quickstartの実行条件としてllama.cpp b12973以上が必要。READMEはqwen4_moeとdraft-mtpのサポートを要件としている。

## 実行条件

- READMEはLinux、Windows、macOSで動作すると記載。QuickstartではHugging Face CLIでGGUFのbase model、LoRA、MTP draftを取得し、llama-serverに指定する。例ではcontext size 98304、GPU layer指定99、draft-mtpを使用する。必要な計算資源の具体的な最小値はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、Hugging Face CLIでQwen4-35B-A3BのQ4_K_M GGUF、omp-v3 LoRA GGUF、対応するMTP draft GGUFを取得する。続けてllama-serverにbase、LoRA、draftを指定し、--spec-type draft-mtpと--spec-draft-n-max 3を設定して起動する。oh-my-piとの接続例は~/.omp/agent/models.ymlにOpenAI互換のlocal providerを設定する方法を示している。

## 変更履歴

- 2026-12-26: 初回登録
