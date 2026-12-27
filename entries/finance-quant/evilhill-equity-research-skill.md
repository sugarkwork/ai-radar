---
name: "Equity Research Skill"
genre: "finance-quant"
url: "https://github.com/evilhill/equity-research-skill"
repo: "evilhill/equity-research-skill"
license: "MIT"
stars: 0
language: "Python"
created: "2026-09-16"
updated: "2026-09-16"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 131
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hxsj64/status/2137121598272647622"]
fetched_at: "2026-12-27T10:35:14.999391+00:00"
---

# Equity Research Skill

## 出来ること

- 企業の事業・競争力・経営陣や財務を調査し、根拠と反証を整理する。適切な場合はFCFF/WACCまたはFCFE/KeによるDCF、感度分析、逆算評価、Bear/Base/Bullシナリオ、保有期間リターンやIRRを扱う。銀行・保険などにはセクターに応じた評価を使う設計。固定テンプレートから、出典リンク付きのHTMLレポートを生成する。

## 目的・背景

- 企業資料などを使った、追跡可能な公開株式調査と評価のワークフローを提供する。READMEは、AIが証拠と仮定を評価し、Pythonが反復可能な計算とレポート描画を担うと説明している。投資判断の根拠や元資料は人が確認する必要がある。

## 依存関係

- インストール手順にはGitが必要。スクリプトとテストはPython標準ライブラリのみを使うとREADMEに記載。調査には利用者が用意する資料および／またはエージェントが利用できる調査ツールが必要で、プロジェクト自体は市場データ配信や自律的な開示資料ダウンローダーではない。

## 実行条件

- README記載の対応エージェントはCodex。ローカルスキル機能とPython 3.9以降が必要。macOS/Linux向けのユーザー単位インストール例が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexのローカルスキル機能を用意し、Python 3.9以降とGitを使ってREADMEのv1.2.0インストール手順を実行する。既存の同名スキルが別のスキルディレクトリにないか確認し、Codexで`$equity-research-skill-v1-2`を呼び出す。企業・ティッカー、取引所、調査基準日、通貨、保有期間、利用可能な資料を指定して調査を依頼する。

## 変更履歴

- 2026-12-27: 初回登録
