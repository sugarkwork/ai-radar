---
name: "vercel/platforms"
genre: "other"
url: "https://github.com/vercel/platforms"
repo: "vercel/platforms"
license: "unknown"
stars: 6738
language: "TypeScript"
created: "2022-01-20"
updated: "2026-07-08"
forks: 1059
open_issues: 23
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7330
archived: false
flags: ["unverified"]
risk_notes: "元投稿の項目03は vercel/next-forge と記載されている一方、確認対象のリポジトリは vercel/platforms。投稿の説明とこのリポジトリの対応関係は確認できない。READMEにライセンスの記載は確認できず、ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xTekki/status/2133351470850339117"]
fetched_at: "2026-12-26T06:19:51.476684+00:00"
---

# vercel/platforms

## 出来ること

- READMEでは、テナントごとのカスタムサブドメイン、テナント別コンテンツ、共通コンポーネントとレイアウト、Redisでのテナントデータ保存、テナント管理用の管理画面を備えたNext.jsアプリ例として説明されている。

## 目的・背景

- サブドメインを使うマルチテナントアプリの構成例。メインドメインにランディングページと管理画面を置き、各テナントを個別のサブドメインに対応させる設計を示す。

## 依存関係

- README記載の構成はNext.js 16、React 19、Upstash Redis、Tailwind 4、shadcn/ui。依存パッケージはpnpm installで導入する手順。

## 実行条件

- Node.js 20.9.0以降。pnpm推奨で、npmまたはyarnも選択肢として記載。READMEの手順ではルートに.env.localを作成し、KV_REST_API_URLとKV_REST_API_TOKENを設定してpnpm devを実行する。Redisアカウントは本番利用時の前提として記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてplatformsディレクトリへ移動し、pnpm installを実行。ルートの.env.localにKV_REST_API_URLとKV_REST_API_TOKENを設定してからpnpm devを起動する。

## 変更履歴

- 2026-12-26: 初回登録
