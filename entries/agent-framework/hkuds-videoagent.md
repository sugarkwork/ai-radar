---
name: "VideoAgent"
genre: "agent-framework"
url: "https://github.com/HKUDS/VideoAgent"
repo: "HKUDS/VideoAgent"
license: "MIT"
stars: 2279
language: "Python"
created: "2025-07-16"
updated: "2026-12-25"
forks: 281
open_issues: 18
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 12
size_kb: 143299
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/bkdgiffug/status/2125915973354147898"]
fetched_at: "2026-12-31T09:31:12.944149+00:00"
---

# VideoAgent

## 出来ること

- 公式READMEは、動画の内容理解・要約・質問応答、クリップの編集、生成技術を使った動画のリメイクを主な機能として説明しています。Light Modeでは自然言語による編集指示、プレビュー、書き出し、動画検索、文字起こしやナレーションを案内しています。これらはREADME記載の機能説明であり、独立した実機評価ではありません。

## 目的・背景

- 動画理解、編集、生成を一つのフレームワークで扱い、ユーザーの指示を意図分析・ツール選択・ワークフロー計画へつなぐことをREADMEは目的として説明しています。

## 依存関係

- Light ModeはOpenRouter APIキーを使い、READMEによればローカルGPUやモデルのダウンロードを必要としません。OpenAI互換エンドポイントとしてOllama、vLLM、LM Studio、ローカル文字起こしとしてfaster-whisperの対応が記載されています。Workflow Modeの依存関係は、提示されたREADME本文だけでは特定できません。

## 実行条件

- READMEはLight ModeとWorkflow Modeを案内し、Light ModeではOpenRouter APIキーを使う構成と、OpenAI互換エンドポイントやfaster-whisperを使う選択肢を記載しています。OS、各モードの完全な環境要件、必要なアカウントや料金条件は、提示されたREADME本文では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README本文に含まれる範囲では、Light ModeについてOpenRouter APIキーを用いた利用が案内されています。具体的なインストール・起動コマンドは提示された本文で確認できないため記載していません。

## 変更履歴

- 2026-12-31: 初回登録
