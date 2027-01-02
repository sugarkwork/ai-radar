---
name: "BowerBot"
genre: "agent-framework"
url: "https://github.com/binary-core-llc/bowerbot"
repo: "binary-core-llc/bowerbot"
stars: 40
forks: 4
open_issues: 14
size_kb: 4164
language: "Python"
created: "2026-03-16"
updated: "2027-01-02"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2138998699871412266"]
fetched_at: "2027-01-02T08:24:02.005438+00:00"
---

# BowerBot

## 出来ること

- 公式READMEによると、会話形式でOpenUSDシーンに接続素材を配置し、マテリアルやネイティブUSD照明を設定できる。単位、階層、参照、バインディングを検証し、作業中のscene.usdaからフラット化したスナップショットを保存できる。READMEは、生成シーンをDCCで開いて確認・調整する前提としている。

## 目的・背景

- OpenUSDパイプラインで素材収集、配置、技術的な整合性確認、パッケージ化を支援するシーン作成エージェントとして説明されている。README記載の機能・効果は作者の説明であり、独立した実機検証結果ではない。

## 依存関係

- READMEにはPython 3.12以上、OpenUSD 26.xの記載がある。LLMはOpenAI、Anthropic、またはlitellm経由のプロバイダーに対応すると説明されている。プロバイダーごとの認証・利用条件は、確認したREADME抜粋では不明。

## 実行条件

- README記載の導入方法は、uv tool install bowerbot、またはPython 3.12以上の環境でpip install bowerbot。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用者向けの最短導入手順として、uv tool install bowerbot、またはPython 3.12以上の環境でpip install bowerbotを実行する。

## 変更履歴

- 2027-01-02: 初回登録
