---
name: "Universal UI Skills"
genre: "coding-agent"
url: "https://github.com/thakur698/universal-ui-skills"
repo: "thakur698/universal-ui-skills"
license: "MIT"
stars: 7
language: "TypeScript"
created: "2026-09-08"
updated: "2026-10-05"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2330
archived: false
flags: ["unverified"]
risk_notes: "ベンチマーク数値と連携の検証状況はREADMEに記載された作者側の報告で、独立した再現確認はしていない。README自身もベンチマークを管理された評価での実験的証拠とし、一般的な優位性の証明ではないとしている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136756114490314891"]
fetched_at: "2026-12-26T23:09:50.371149+00:00"
---

# Universal UI Skills

## 出来ること

- READMEによると、UI制作向けの26スキルを収録し、`ui-master`がデザイン方針、参照分析、デザイン設定、構成計画、実装、モーション、レスポンシブ対応、アクセシビリティ、視覚的な確認と修正、プリフライト確認を順に進める。クリティーク後の修正ループは最大3回と記載されている。

## 目的・背景

- AIエージェントが既定の汎用的なデザインに寄る問題に対し、参照や測定可能なデザイン設定、構成計画、批評、最終チェックをワークフローに組み込むことを目的としている。README掲載のベンチマークは作者側の管理評価であり、READMEも普遍的な品質保証ではないと説明している。

## 依存関係

- READMEには導入時に`npx skills`を使う手順が記載されている。個々のスキルや各連携の追加依存関係は、提示されたREADMEだけでは特定できない。

## 実行条件

- READMEの導入例は`npx skills add https://github.com/thakur698/universal-ui-skills`。個別スキルは`--skill "ui-master"`を指定して追加できる。利用者のエージェント環境ごとの要件は提示されたREADMEだけでは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ全体を導入した後、エージェントに「Use ui-master to build a pricing page for a developer-tools product. Operate mode, high density.」のように`ui-master`を指定して依頼する。READMEによると、実装前にDesign Read、デザイン設定、構成計画を作成する。

## 変更履歴

- 2026-12-26: 初回登録
