---
name: "BigMoeOnEdge"
genre: "model-serving"
url: "https://github.com/Helldez/BigMoeOnEdge"
flags: ["unverified"]
risk_notes: "投稿が指すdocs/bench-dataディレクトリの内容・役割は添付READMEに記載がなく未確認。README中の性能・対応環境に関する説明はプロジェクト側の記述であり、独立実測として確認していない。"
repo: "Helldez/BigMoeOnEdge"
stars: 1704
forks: 177
open_issues: 58
size_kb: 48875
language: "C++"
created: "2026-07-10"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122616674230694271"]
fetched_at: "2026-12-22T17:59:27.063138+00:00"
---

# BigMoeOnEdge

## 出来ること

- READMEによると、llama.cppが読み込める任意のMoE GGUFを実行できる。重みの一部をメモリに保持し、残りのエキスパートをストレージから読み込む設計と説明されている。デスクトップ／スマートフォンアプリと、OpenAI・Anthropic API互換のbmoe-serverが案内されている。

## 目的・背景

- READMEは、モデル全体を端末メモリに収められない場合にも、CPU、統合GPU、NPU、またはGPUを使ってMoEモデルを動かすことを目的として説明している。性能や対応機器に関する記載はプロジェクト側の説明である。

## 依存関係

- READMEはllama.cppを基盤としていると記載している。LinuxデスクトップアプリのウィンドウにはWebKitGTK 4.1が必要とされる。ほかの依存関係は添付READMEの確認範囲では特定できない。

## 実行条件

- READMEに記載された対象はAndroid、iOS、macOS、Windows、Linux。対応CPU・アクセラレーターはOSや構成ごとに異なる。LinuxではAppImageの実行にWebKitGTK 4.1が必要で、`--server`を使う場合はサーバー単体で実行できると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、CLIツールはGitHubのlatest releaseにあるインストールスクリプトを使って導入できる。モデル実行例は `bmoe-cli -m model.gguf --auto -p "Explain MoE routing."`、計画表示例は `bmoe-cli -m model.gguf --plan`。サーバー例は `bmoe-server -m model.gguf -c 32768`。インストール用スクリプトの実行や実機での動作確認は行っていない。

## 変更履歴

- 2026-12-22: 初回登録
