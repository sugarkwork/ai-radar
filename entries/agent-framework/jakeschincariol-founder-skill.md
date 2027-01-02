---
name: "The Founder skill"
genre: "agent-framework"
url: "https://github.com/Jakeschincariol/founder-skill"
repo: "Jakeschincariol/founder-skill"
license: "MIT"
stars: 7523
language: "Python"
created: "2026-10-07"
updated: "2026-10-07"
forks: 998
open_issues: 26
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 51
archived: false
flags: ["unverified"]
risk_notes: "購入者パネルは実顧客の調査や売上予測ではなく、READMEは言語モデルが同意的になりやすいため購入率を上限として読むよう説明している。記載されたツールや手順の実用性・再現性は独立確認していない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2138961016587235609"]
fetched_at: "2027-01-02T07:30:30.940817+00:00"
---

# The Founder skill

## 出来ること

- READMEによると、事業アイデアの評価、競合調査、購入者パネルのシミュレーション、価格設定、オファー、ユニットエコノミクス、マーケティング、ブランド、運営、ローンチ、事業計画作成を行う11種類のClaude skillを含む。購入者パネルは既定で100人分のbuyer agentを用いると説明されている。

## 目的・背景

- ローンチ前に事業案や価格、コストなどを整理し、検討材料を作るためのskill集。READMEは、購入者パネルの回答を実顧客の声や予測として扱わず、重要な判断は実際の人で確認するよう案内している。

## 依存関係

- READMEはツールを標準ライブラリのみのPythonで実装し、pip installは不要と説明している。Claude Codeではpluginとして導入する方法が記載され、各SKILL.mdをチャットに貼って使う方法も案内されている。

## 実行条件

- README記載のPythonツールはPython 3.8以降が必要。READMEにはネットワークに接続しないツールとの説明がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、ClaudeにリポジトリURLを渡して「install skill」と依頼するか、Claude Codeで `/plugin marketplace add Jakeschincariol/founder-skill` と `/plugin install founder-skill@founder-skill` を実行する。Claude Codeを使わない場合は、単一のSKILL.mdをチャットに貼る方法も記載されている。

## 変更履歴

- 2027-01-02: 初回登録
