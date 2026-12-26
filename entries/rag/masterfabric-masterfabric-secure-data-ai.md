---
name: "MasterFabric · Secure Data AI"
genre: "rag"
url: "https://github.com/masterfabric/masterfabric-secure-data-ai"
repo: "masterfabric/masterfabric-secure-data-ai"
license: "unknown"
stars: 0
language: "Python"
created: "2026-11-21"
updated: "2026-11-23"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 65
size_kb: 3298
archived: false
flags: ["unverified"]
risk_notes: "README抜粋にQuickstart以降の内容が含まれず、依存関係、実行条件、最短手順、制限事項は確認できない。READMEの評価値はリポジトリ作者による報告で、独立実測ではない。リポジトリのライセンスはAPI情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/gurkandev/status/2124024662413770896"]
fetched_at: "2026-12-26T10:16:42.103035+00:00"
---

# MasterFabric · Secure Data AI

## 出来ること

- 合成データを対象に、PIIの検出・マスキング、DuckDBでの列マスキングと行フィルタ、ACL適用後に検索するRAG、OWASP LLM向けガードレール、プロンプトインジェクション対策、ハッシュチェーン監査ログ、消去処理、データ主体リクエスト処理を扱う。README記載の評価では、RAG評価で未許可チャンクが99.6%から0、コンテキスト内PIIエンティティが4,476から0になったと作者が報告している。これらはREADME内の評価結果であり、独立実測ではない。

## 目的・背景

- READMEによると、合成トルコ顧客データ上でAI向けデータセキュリティ制御を実装・評価するプロジェクト。実在の個人データは使用せず、データは `sdai/synth.py` で生成すると説明している。

## 依存関係

- README抜粋では依存関係の一覧を確認できない。

## 実行条件

- README抜粋ではOS、必要環境、実行条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README抜粋にQuickstartの手順が含まれていないため確認できない。

## 変更履歴

- 2026-12-26: 初回登録
