---
name: "Knolo"
genre: "agent-framework"
url: "https://github.com/HiveForensics-AI/knolo-core"
flags: ["unverified"]
risk_notes: "投稿にあるMCP経由のマウントと、ベクトルデータベースに依存しないという説明は、添付READMEでは確認できない。READMEはKnoloがモデルを呼び出さず、エージェントも実行しないと説明している。"
repo: "HiveForensics-AI/knolo-core"
stars: 945
forks: 339
open_issues: 1178
size_kb: 7621
language: "JavaScript"
created: "2025-08-24"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/GitTrend0x/status/2134808689936674832"]
fetched_at: "2026-12-21T06:00:51.953426+00:00"
---

# Knolo

## 出来ること

- 公式READMEによると、知識をKnowledge Imageというファイルにまとめ、digestで固定し、別のマシンでローカルにマウントして検証できる。クエリはreceipt IDとstate rootを返し、receiptファイルはクエリを実行したマシン上に残る。検証は整合性確認であり、主張が正しいことの証明ではない。Knoloはモデルを呼び出さず、エージェントを実行しない。

## 目的・背景

- READMEは、アプリケーションに閉じた不透明なコンテキストではなく、検査・検証・移行できる知識を扱う基盤としてKnoloを説明している。V5 Knowledge Imageは、決定的なエンコード、SHA-256 root、セクションごとの境界とdigest、コミット履歴を備えると記載されている。検証可能性は内容の真実性を保証しない。

## 依存関係

- READMEには、`@knolo/core`やCLIなど複数パッケージのバージョンと依存関係が記載されている。対象バージョンによって利用可能な機能が異なるため、パッケージとバージョンの記載を確認すること。

## 実行条件

- READMEはKnowledge Imageをローカルにマウントする方式を説明している。対象READMEの記載から、対応OSや必要なランタイム全体は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの概要にある手順は、(1) エージェントが知識をファイルにまとめる、(2) 別のマシンでそのファイルをマウントする、(3) digestをpinとして照合する、(4) クエリ結果のreceipt IDとstate rootを確認する、という流れ。READMEは詳細ガイドとして「two agents sharing knowledge」を案内している。

## 変更履歴

- 2026-12-21: 初回登録
