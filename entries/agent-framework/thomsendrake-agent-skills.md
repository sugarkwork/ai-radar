---
name: "Agent Skills"
genre: "agent-framework"
url: "https://github.com/ThomsenDrake/agent-skills"
repo: "ThomsenDrake/agent-skills"
stars: 0
forks: 0
open_issues: 0
size_kb: 1512
language: "TypeScript"
created: "2026-08-07"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 47
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ThomsenDrake/status/2122816406093959559"]
fetched_at: "2026-12-23T07:37:56.313846+00:00"
---

# Agent Skills

## 出来ること

- AIエージェント向けの再利用可能なスキル集。Omi API利用の指針、設計・実装ワークフローのpstack、対人文章の推敲を支援するno-slop-grenade、第一原理と証拠に基づく検討を促すa-bit-delusionalを収録する。用途はREADMEの説明に基づく。

## 目的・背景

- Agent Skillsのオープン標準に沿い、対応エージェント間で利用できる自己完結型のスキルを提供する。pstackは作者によれば上流を毎日同期し、検査に失敗した更新はレビュー用PRに送る。

## 依存関係

- 各スキルのSKILL.mdにある互換性要件と参照リソースを確認する。pstack自動更新ではMistral Large 4を使う場合があり、ビルドジョブにMISTRAL_API_KEYが必要とされる。全スキル共通の追加依存関係はREADMEに明記されていない。

## 実行条件

- Agent Skills対応クライアントのスキル読み込み機能を使う。配置先と導入コマンドはエージェントによって異なる。認証情報は承認済みのシークレットストアまたは実行時注入で供給する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. skills/から必要なディレクトリを選ぶ。
2. SKILL.mdと互換性要件、参照リソースを確認する。
3. ディレクトリ全体をクライアントの対応する方法で導入する。
4. pstackではsetup-pstackから始め、次にpoteto-modeを使う。

## 変更履歴

- 2026-12-23: 初回登録
