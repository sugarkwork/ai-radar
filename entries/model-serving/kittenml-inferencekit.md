---
name: "inferencekit"
genre: "model-serving"
url: "https://github.com/KittenML/inferencekit"
repo: "KittenML/inferencekit"
license: "Apache-2.0"
stars: 38
language: "Python"
created: "2026-11-04"
updated: "2026-12-07"
forks: 2
open_issues: 0
commits_30d: 30
commit_cadence: "daily"
commits_90d: 45
size_kb: 3077
archived: false
flags: ["unverified"]
risk_notes: "READMEのShowcaseにある性能値は作者側のテスト構成に関する報告であり、独立した再現確認ではない。各値は記載されたハードウェア、ベースライン、品質条件に依存する。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/ai_hakase_/status/2121348389568651401"]
fetched_at: "2026-12-12T14:19:35.519100+00:00"
---

# inferencekit

## 出来ること

- 公式READMEによると、Claude Code、Codex、OpenCode向けプラグインで、再利用可能なCLIおよびMCPツールを備える。モデル、ハードウェア、目標を入力として、ワークロードに適合する推論エンジンを探し、ベンチマークと調整を行う。対象はテキスト、画像、音声、動画モデル。モデルの対応範囲はランタイムと計測アダプターの対応状況に依存する。

## 目的・背景

- コーディングエージェントを推論エンジニアとして使い、異なるハードウェアでモデルの推論を高速化することを目的としている。READMEは、計測したボトルネックに応じた調査・最適化と、正確性・品質を確認しながら進めるワークフローを説明している。

## 依存関係

- README本文で確認できた範囲では、固定の推論エンジン一覧ではなく、vLLM、SGLang、llama.cpp、TensorRT-LLMなどを例示している。プロファイラーはハードウェアに応じてNsight、ROCmツール、InstrumentsおよびMetalを使うと説明されている。具体的な必須依存関係は確認できない。

## 実行条件

- Claude Code、Codex、OpenCodeのいずれかと、対象モデル・ハードウェア・実際のワークロードが必要となる。READMEは、それらが不明な場合は作業開始前に質問すると説明している。対応するモデル範囲はランタイムと計測アダプターに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 受領したREADME本文には導入手順の節見出しはあるが、実行可能なコマンドを含む手順本文は含まれていないため、具体的な最短手順は確認できない。

## 変更履歴

- 2026-12-12: 初回登録
