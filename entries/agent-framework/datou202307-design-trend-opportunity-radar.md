---
name: "Trend Opportunity Radar"
genre: "agent-framework"
url: "https://github.com/datou202307-design/trend-opportunity-radar"
repo: "datou202307-design/trend-opportunity-radar"
license: "MIT"
stars: 52
language: "Python"
created: "2026-08-06"
updated: "2026-08-26"
forks: 8
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 966
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明は作者による記述。実際のプラットフォーム調査での性能や再現性は独立確認していない。README自身も、初回利用の外部検証と実データでの3日間比較は未完了としている。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Karloeb0/status/2131234267078550009"]
fetched_at: "2026-12-27T21:35:20.592499+00:00"
---

# Trend Opportunity Radar

## 出来ること

- READMEによると、トピックと対象プラットフォームを指定して、ソーシャルリスニング、市場調査、競合ユーザー調査、コンテンツ調査、製品需要検証を行い、HTML・Markdown・JSONのローカルレポートを作成する。合成データを使うデモも含まれる。これらの機能説明は作者の記述であり、実データでの性能は独立確認していない。

## 目的・背景

- 検索結果の要約だけで終わらせず、情報源を開いて確認し、反例や根拠の限界を示し、次の検証行動につなげることを目的とするAgent Skillとして説明されている。

## 依存関係

- READMEには、手動実行経路としてPython 3のシェル、導入例として`npx skills add datou202307-design/trend-opportunity-radar -g`が記載されている。すべての利用経路で必要となる依存関係の一覧は、確認できたREADME抜粋には記載されていない。

## 実行条件

- READMEの例では、トピックと調査対象プラットフォームを指定してAgentに調査を依頼する。合成データのデモはUbuntu、macOS、その他Python 3シェル向けの`python3`コマンドと、Windows PowerShell向けの`py -3`コマンドが掲載されている。実調査では対象プラットフォームに必要な読み取り機能を確認するとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 必要な場合に`npx skills add datou202307-design/trend-opportunity-radar -g`で導入し、新しいAgentタスクで`Use trend-opportunity-radar to analyze AI travel planning on YouTube for product-demand validation.`のようにトピックとプラットフォームを指定する。実調査をせずデモを試す場合は`python3 skills/trend-opportunity-radar/scripts/trend_radar.py demo --output-dir ./trend-radar-demo`を実行し、生成された`trend-report.html`を開く。デモ出力は合成データで、実プラットフォームの結論ではないとREADMEに明記されている。

## 変更履歴

- 2026-12-27: 初回登録
