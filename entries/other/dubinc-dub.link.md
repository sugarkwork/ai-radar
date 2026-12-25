---
name: "Dub Links"
genre: "other"
url: "https://github.com/dubinc/dub.link"
flags: ["unverified"]
risk_notes: "READMEのライセンス説明ではコアはAGPLv3、/eeは商用ライセンス。リポジトリ全体がAGPLv3とは限らない。元投稿の取得済み抜粋にはDubへの具体的な言及がない。 GitHub APIでライセンスを確認できていません。"
repo: "dubinc/dub.link"
stars: 25352
forks: 3447
open_issues: 69
size_kb: 87015
language: "TypeScript"
created: "2022-08-27"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 1
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RealMarvelX/status/2133504228270178638"]
fetched_at: "2026-12-25T07:18:31.114216+00:00"
---

# Dub Links

## 出来ること

- 短縮リンクとコンバージョン追跡を扱う、オープンソースのリンクアトリビューション基盤。READMEではセルフホスティングも案内している。

## 目的・背景

- リンクの作成と成果の追跡に利用する基盤。作者はデータとデザインをより制御する方法としてセルフホスティングを紹介している。

## 依存関係

- READMEの技術構成にはNext.js、TypeScript、Prisma、Upstash、Tinybird、PlanetScaleなどが挙げられている。個々の外部サービスがセルフホスティングで必須かはREADMEからは確定できない。

## 実行条件

- READMEの推奨開発バージョンはNode v23.11.0、pnpm 9.15.9。セルフホスティングとローカル開発の詳細は各公式ガイドを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル開発は https://dub.co/docs/local-development の手順に従う。開発データの追加は apps/web に移動して `pnpm run script dev/seed` を実行する。`--truncate` は既存データを削除するため、必要性を確認する。セルフホスティングは https://dub.co/docs/self-hosting/guide を参照。

## 変更履歴

- 2026-12-25: 初回登録
