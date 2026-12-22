---
name: "Design DNA"
genre: "coding-agent"
url: "https://github.com/zanwei/design-dna"
repo: "zanwei/design-dna"
stars: 2307
forks: 145
open_issues: 3
size_kb: 672
language: "JavaScript"
created: "2026-03-23"
updated: "2026-08-28"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135030783207411747"]
fetched_at: "2026-12-22T00:14:59.129129+00:00"
---

# Design DNA

## 出来ること

- 公式READMEによると、スクリーンショット・画像・URLを参照して、デザインシステムの測定可能なトークン、定性的なスタイル、視覚効果を含むDesign DNA JSONを作成し、そのJSONとコンテンツを使ってデザインを実装するエージェントスキル。READMEはJSONの保存・共有・再利用も説明している。これらはREADMEに記載された機能・効果で、独立した実測結果ではない。

## 目的・背景

- READMEは、参照デザインの視覚的特徴を構造化・再利用可能にし、「そのサイトのように」という主観的な指示を、エージェントが利用できるデザイン仕様にする目的を説明している。

## 依存関係

- READMEの前提条件はNode.js環境とnpxコマンドを実行できること。任意の色測定・検証スクリプトをローカルで使う場合は、README記載の手順でscripts用の依存関係をインストールする。

## 実行条件

- Agent Skills仕様に従うとREADMEに記載。通常の導入は対応エージェントへのskills CLI経由。任意の測定スクリプトはローカルクローンのルートから実行し、スキルとして導入した場合は、エージェントが読み込んだSKILL.mdの絶対パスを基準にスクリプトを解決するとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.jsとnpxが使える環境で `npx skills add zanwei/design-dna` を実行する。READMEには特定エージェント向けの導入例として `npx skills add zanwei/design-dna -a cursor -g -y` と `npx skills add zanwei/design-dna -a claude-code -g -y` も記載されている。参照デザインをエージェントに渡してDesign DNA JSONを作り、そのJSONとコンテンツを与えて実装する流れもREADMEに説明されている。

## 変更履歴

- 2026-12-22: 初回登録
