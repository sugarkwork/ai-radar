---
name: "SkillCorpus"
genre: "rag"
url: "https://github.com/EverMind-AI/SkillCorpus"
repo: "EverMind-AI/SkillCorpus"
license: "Apache-2.0"
stars: 723
language: "Python"
created: "2026-08-11"
updated: "2026-12-21"
forks: 119
open_issues: 5
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 5
size_kb: 11124
archived: false
flags: ["unverified"]
risk_notes: "検索性能やベンチマーク結果はREADMEおよびリンク先論文に記載された作者側の報告で、独立した再現確認はしていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2135699538803302801"]
fetched_at: "2026-12-24T05:14:49.399806+00:00"
---

# SkillCorpus

## 出来ること

- 公開リポジトリにあるSKILL.mdを集約し、安全性・ライセンス・品質のゲートを適用して、タスクに合うスキルを検索・選択するオープンソースのパイプラインです。独自のソースレジストリでコーパスを構築したり、分類・重複排除・検索・エクスポート・評価・ホスト連携を変更したりできます。READMEでは、SkillHubの検索層を使うことでエージェントにタスク別の手順知識を渡せると説明しています。

## 目的・背景

- 散在するSKILL.mdを整理し、エージェントが回答時にタスクに合う手順知識を利用できるようにすることを目的としています。SkillHubはホストされたサービスとして案内されており、このリポジトリはその背後にあるコーパス・検索・評価・エクスポート・プラグイン層を扱います。効果やベンチマーク値はREADMEに記載された作者側の報告です。

## 依存関係

- READMEの確認範囲では、リポジトリ全体の依存パッケージや必要なバージョンは特定できません。

## 実行条件

- READMEはSkillHubをリポジトリをcloneせず利用できると案内しています。また、検索モデルをセルフホストして独自のエージェントホストに接続する用途を示しています。セルフホスト時の具体的な環境要件・導入手順は、確認したREADMEの記載範囲では不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある利用方針は、ホスト版SkillHubを使うか、リポジトリをcloneして独自のソースレジストリ、キュレーション、検索、エクスポート設定を構成することです。具体的なコマンドを伴うセットアップ手順は、確認したREADMEの記載範囲では確認できません。

## 変更履歴

- 2026-12-24: 初回登録
