---
name: "Medusa"
genre: "other"
url: "https://github.com/medusajs/medusa"
license: "unknown"
flags: ["unverified"]
risk_notes: "オープンコア。GitHubのライセンス測定値はunknown。READMEではコアはMIT、RBAC・OIDC認証・監査のEnterprise Editionパッケージは商用契約が必要と記載。日本語対応は不明。 GitHub APIでライセンスを確認できていません。"
repo: "medusajs/medusa"
stars: 37793
forks: 5649
open_issues: 128
size_kb: 961921
language: "TypeScript"
created: "2020-01-18"
updated: "2026-12-20"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134681733203116222"]
fetched_at: "2026-12-20T21:25:46.362548+00:00"
---

# Medusa

## 出来ること

- 商品、カート、注文、決済の機能を利用して、B2B・DTCストア、マーケットプレイス、POSなどを構築できる。管理画面、Store/Admin API、拡張用SDKを含む。

## 目的・背景

- コマースの基本ロジックを再実装せず、用途に合わせてカスタマイズするための基盤。

## 依存関係

- ローカル作成にはNode.js v22.22.0以降と稼働中のPostgreSQLが必要。リポジトリはYarn workspacesのモノレポ。決済やストレージなどの外部連携には対応プロバイダーを利用する。

## 実行条件

- READMEはローカル環境と管理型のMedusa Cloudを案内している。対応OSの明記は添付READMEにない。Enterprise Editionの指定パッケージには商用契約が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js v22.22.0以降とPostgreSQLを用意し、`npx create-medusa-app@latest my-medusa-store` を実行する。サーバーと管理画面がセットアップされ、Next.js Starter Storefrontは任意。詳細はhttps://docs.medusajs.com/learn/installation を参照。

## 変更履歴

- 2026-12-20: 初回登録
