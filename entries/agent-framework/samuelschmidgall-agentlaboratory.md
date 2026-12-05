---
name: "Agent Laboratory"
genre: "agent-framework"
url: "https://github.com/SamuelSchmidgall/AgentLaboratory"
repo: "SamuelSchmidgall/AgentLaboratory"
license: "MIT"
stars: 5943
language: "Python"
created: "2025-01-08"
updated: "2025-08-20"
forks: 806
open_issues: 75
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1424
archived: false
flags: ["unverified"]
risk_notes: "READMEは他言語での実行を広く検証していないと述べている。日本語での機能対応は確認できない。最終更新日は2025-08-20で、測定上の直近30日・90日のコミット数はいずれも0。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/DivyanshT91162/status/2125833973205270704"]
fetched_at: "2026-11-26T09:22:02.284600+00:00"
---

# Agent Laboratory

> 出典の確認日時: 2026-11-26 09:21 UTC ～ 2026-11-26 09:22 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、LLMを使う専門エージェントが文献レビュー、研究計画、実験、レポート作成を支援するエンドツーエンドの研究ワークフローとして説明されている。AgentRxivを通じた研究のアップロード、取得、蓄積も紹介されている。

## 目的・背景

- 研究者のアイデア実装を支援し、コーディングや文書作成など反復的な作業を補助することを目的としている。READMEの説明はプロジェクト提供者によるもので、独立した効果測定を示すものではない。

## 依存関係

- README記載の実行環境はPython 3.12推奨で、`requirements.txt`のライブラリをインストールする。LLMバックエンドとしてOpenAIのo1、o1-preview、o1-mini、gpt-4o、o3-miniと、DeepSeekのdeepseek-chat（deepseek-v3）を記載。LaTeXソースのコンパイルには任意でpdflatexを導入する。

## 実行条件

- READMEの手順はPython仮想環境、依存ライブラリのインストール、設定YAMLを指定した起動を案内している。pdflatexを導入しない場合は`--compile-latex "false"`でPDFコンパイルを無効化できる。LLMバックエンドは`--llm-backend`で指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、リポジトリを取得して`python -m venv venv_agent_lab`を作成・有効化し、`pip install -r requirements.txt`を実行する。その後、`python ai_lab_repo.py --yaml-location "experiment_configs/MATH_agentlab.yaml"`で起動する。実行には選択したLLMバックエンドの設定が必要。

## 変更履歴

- 2026-12-05: 初回登録
