---
name: "Baserow"
genre: "other"
url: "https://github.com/baserow/baserow"
repo: "baserow/baserow"
license: "unknown"
stars: 6616
language: "Python"
created: "2020-07-20"
updated: "2026-12-28"
forks: 813
open_issues: 1240
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 308766
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/AKhomssi/status/2137506093479899398"]
fetched_at: "2026-12-28T12:52:11.362477+00:00"
---

# Baserow

## 出来ること

- 公式READMEでは、共有データベース上でAIエージェント、オートメーション、アプリやポータル、ダッシュボードを構築できると説明されている。Cloud利用またはセルフホストに対応すると記載。

## 目的・背景

- 小規模事業者にも業務運用の基盤が必要という投稿の文脈で、投稿者はBaserowをERP・CRM・データベース・BIの基盤候補として紹介している。公式READMEは、Airtableのオープンソース代替を掲げている。

## 依存関係

- READMEはDjango、Vue.js、PostgreSQLを利用技術として挙げている。個別の依存バージョンや構成条件はREADME抜粋から確認できない。

## 実行条件

- READMEにDocker起動例とDocker、Helm、Docker Compose等の導入案内がある。例ではbaserow/baserow:3.0.2を使用。必要なホスト資源や各方式の詳細条件はREADME抜粋から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のDocker例: `docker run -v baserow_data:/baserow/data -p 80:80 -p 443:443 baserow/baserow:3.0.2`。これは公式README掲載の起動例であり、この環境での実行確認はしていない。

## 変更履歴

- 2026-12-28: 初回登録
