---
name: "Mirabase"
genre: "rag"
url: "https://github.com/mirabase/mirabase"
repo: "mirabase/mirabase"
license: "Apache-2.0"
stars: 1129
language: "TypeScript"
created: "2026-12-07"
updated: "2026-12-22"
forks: 61
open_issues: 100
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 35287
archived: false
flags: ["unverified"]
risk_notes: "README記載のベンチマーク値は作者側の報告で、独立検証されていない。提示されたREADMEにはベンチマーク条件の詳細やローカル実行手順の本文が含まれていないため、再現性と具体的な導入手順は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135057079819989205"]
fetched_at: "2026-12-22T03:59:41.400720+00:00"
---

# Mirabase

## 出来ること

- 公式READMEによると、Mirabaseはバージョン管理されたファイル、検索可能な知識、長期記憶をまとめ、タスクごとにトークン予算内の出典付きコンテキストを生成する。MCPクライアント間でSpaceを共有でき、REST APIおよびTypeScript・Python・Go SDKから利用できる。

## 目的・背景

- READMEは、エージェントのコンテキストを改善するためのシステムと位置づけている。作者側のベンチマーク報告では、Claude Haikuで回答したLoCoMo 1,540問について、全量コンテキストと比べ入力トークンを82%削減し、正解率の96%を維持したとしている。数値はREADME記載の報告であり、独立検証済みの結果ではない。

## 依存関係

- 提示されたREADME部分から具体的な依存関係は確認できない。

## 実行条件

- READMEはセルフホストまたはMirabase Cloudでの利用、MCPクライアント・REST API・SDK経由の接続を案内している。OS、必要バージョン、具体的な実行要件は提示されたREADME部分では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは「Run it locally」と「Connect your agent or your code」への案内を掲載しているが、提示された本文には手順の詳細が含まれていない。

## 変更履歴

- 2026-12-22: 初回登録
