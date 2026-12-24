---
name: "quant-strategies"
genre: "finance-quant"
url: "https://github.com/Carm1ne6/quant-strategies"
repo: "Carm1ne6/quant-strategies"
license: "MIT"
stars: 470
language: "Python"
created: "2026-12-10"
updated: "2026-12-11"
forks: 76
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3033
archived: false
flags: ["unverified"]
risk_notes: "戦略の有効性、バックテスト期間・手数料・検証条件、実運用での成績はREADMEの提示範囲から確認できない。GPT-6.3 Astraの機能や最大24時間の実行に関する記述もREADME上の主張であり、独立確認していない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Ryrenz/status/2133836175009894822"]
fetched_at: "2026-12-24T06:07:06.042539+00:00"
---

# quant-strategies

## 出来ること

- READMEでは、Codex・Claude Code・Grok Bot向けの34スキル、14の定量戦略、10のデータボット、10のデスクを提供すると説明している。戦略の例としてトレンド、キャリー、ベッティング・アゲインスト・ベータ、ペア取引、統計的裁定取引を挙げている。

## 目的・背景

- READMEは、公開されたファンド戦略や資料をもとに、データ取得、戦略の実行、ペーパーポートフォリオの作成、結果メモの出力をAIエージェントに行わせるためのプレイブックとして紹介している。性能や投資成果は独立確認していない。

## 依存関係

- READMEの手順では、戦略・ボット用のrequirementsファイル、Astra用のrequirementsファイル、およびCodex利用時のnpmパッケージを使う。個別依存パッケージやバージョンの詳細は、ここで確認できるREADME本文には記載されていない。

## 実行条件

- README記載の例では、戦略・ボットはPythonから実行する。AstraはCodex利用時にセットアップスクリプトとnight.shまたはdesk.shを使い、API利用時はOPENAI_API_KEYを設定してagent.pyを実行する。READMEはdry-runをキーなしで実行できると説明している。CodexのPersistent modeは最大24時間の実行に使うとREADMEが述べているが、その機能・条件は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリをcloneしてディレクトリへ移動し、Codexでは ./astra/setup.sh（Windowsでは .\astra\setup.ps1）を実行した後、./astra/night.sh または ./astra/desk.sh を起動する。個別戦略は requirements をインストールして python strategies/aqr-tsmom/strategy.py で実行する例がある。

## 変更履歴

- 2026-12-24: 初回登録
