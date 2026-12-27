---
name: "US Stock Analyst Skill"
genre: "finance-quant"
url: "https://github.com/JudeMei/us-stock-analyst-skill"
repo: "JudeMei/us-stock-analyst-skill"
license: "unknown"
stars: 0
language: "unknown"
created: "2026-10-27"
updated: "2026-10-27"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 22
archived: false
flags: ["unverified"]
risk_notes: "READMEの確認日は2026-10-26。ホストの検索・文書アクセス機能が必要。利用可能な機能やメニューはアカウント、ワークスペース設定、アプリ版により異なる。市場データの遅延・欠落・改訂や、SEC XBRL集計の限界があり、分析の実用性・再現性は独立確認していない（unverified）。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hxsj64/status/2137121598272647622"]
fetched_at: "2026-12-27T10:36:15.354259+00:00"
---

# US Stock Analyst Skill

## 出来ること

- READMEによると、米国上場企業のファンダメンタル調査と価値重視の評価を行う再利用可能なChatGPT/Codexスキル。公開提出書類、発行企業のIR資料、公開情報を用い、財務報告・重要事象、企業情報、市場価格、金利・マクロ入力の出典選択と確認上の注意を案内する。個別の分析結果や予測精度はREADMEで実証されていない。

## 目的・背景

- 公開情報に基づく企業調査の流れをスキルとして再利用する。READMEは一般的な教育目的の調査であり、個別の投資・法律・税務助言ではないと説明している。

## 依存関係

- スキル自体にスクリプトやツール依存はない。ライブ調査にはホスト側のウェブ検索、または利用者が提供する文書へのアクセスが必要。SECの提出書類・XBRL APIにはAPIキー不要とREADMEに記載されているが、SECのアクセス要件に従う必要がある。

## 実行条件

- ChatGPTではSkills機能が利用可能な対象プラン・ワークスペース設定が必要。Codexではユーザー共通またはリポジトリ内の指定パスに配置する方法がREADMEに記載されている。現在の分析では最新の年次・四半期提出書類と重要な後続提出を確認し、市場価格には時刻・通貨・遅延表示を付ける手順を推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ZIPまたは展開済みスキルフォルダをREADME記載のChatGPT Skills画面からアップロードしてレビュー・導入するか、Codexの `~/.agents/skills/us-stock-analyst/` または `<repository>/.agents/skills/us-stock-analyst/` に配置する。利用時は対象企業・ティッカーと調査期間を指定し、最新提出書類・後続開示の確認を依頼する。重要な数値と仮定は元資料で確認する。

## 変更履歴

- 2026-12-27: 初回登録
