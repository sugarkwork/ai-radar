---
name: "Darwin Gödel Machine (DGM)"
genre: "agent-framework"
url: "https://github.com/jennyzzt/dgm"
repo: "jennyzzt/dgm"
license: "Apache-2.0"
stars: 2646
language: "Python"
created: "2025-05-23"
updated: "2025-08-13"
forks: 482
open_issues: 30
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8954
archived: false
flags: ["malicious", "unverified"]
risk_notes: "READMEのSafety Considerationに、信頼できないモデル生成コードを実行し、能力やアラインメントの限界により破壊的に動作する可能性があると記載されています。 READMEは、モデル生成コードを実行することに伴う安全上のリスクを明記しています。生成コードが破壊的に動作する可能性があるとの説明は作者による注意喚起であり、独立検証ではありません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131904386225860915"]
fetched_at: "2026-12-27T08:17:33.738354+00:00"
---

# Darwin Gödel Machine (DGM)

## 出来ること

- READMEによると、DGMは自身のコードを反復的に変更し、各変更をコーディングベンチマークで評価するシステムです。READMEにはSWE-benchとPolyglotの評価環境に関する準備手順もあります。

## 目的・背景

- コードを変更する能力も含めてエージェントを反復的に改善し、ベンチマークで変更を実証評価するシステムとして説明されています。これはREADMEの説明であり、ここでは独立した性能評価を確認していません。

## 依存関係

- READMEの手順では、Python仮想環境にrequirements.txtをインストールします。分析用にはGraphvizとrequirements_dev.txtが任意で案内されています。SWE-benchの指定コミットを取得してeditable installし、Polyglotのデータ準備も行います。

## 実行条件

- READMEはOpenAIとAnthropicのAPIキー設定、Dockerの動作確認、Gitのユーザー名・メール設定を案内しています。OSの詳細な対応範囲や必要なAPI利用条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのSetup手順に従ってAPIキーを設定し、Dockerを確認します。Python仮想環境を作成してrequirements.txtをインストールし、SWE-benchを指定コミットで準備、Polyglotのデータを準備した後、`python DGM_outer.py`を実行します。デフォルトの出力先は`output_dgm/`です。

## 変更履歴

- 2026-12-27: 初回登録
