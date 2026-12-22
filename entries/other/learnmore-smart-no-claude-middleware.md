---
name: "no-claude-middleware"
genre: "other"
url: "https://github.com/Learnmore-smart/no-claude-middleware"
repo: "Learnmore-smart/no-claude-middleware"
license: "unknown"
stars: 0
language: "JavaScript"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 20
archived: false
flags: ["unverified"]
risk_notes: "ブロック機能、IP範囲データ、各アダプターの実環境での動作や適合性は独立に検証していない。MITNA-1.0の利用条件はREADME記載の説明に基づく。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2135147254990491764"]
fetched_at: "2026-12-22T12:16:51.019703+00:00"
---

# no-claude-middleware

## 出来ること

- READMEによると、Anthropicのクローラー、Claude-Agent、Claude Code、および記載されたAnthropic IP範囲を対象にするL7 HTTP・エッジミドルウェア。User-Agent、CIDR、Signature-Agent、Originを判定でき、Express、Next.js Edge、Cloudflare Workers、Hono、Fastify、raw Node http向けのアダプターを案内している。ブロック時の既定ステータスは451で、log-onlyモードも説明されている。機能説明はREADME記載であり、実環境での動作確認はしていない。

## 目的・背景

- READMEでは、Cloudflare、CDN、リバースプロキシ経由のHTTPリクエストに対し、ヘッダー上のクライアント識別情報を評価するアプリケーション層の対策として説明している。これは配布者の説明であり、実効性は独立に確認していない。

## 依存関係

- READMEはzero-dependencyと説明し、Quickstartに追加インストールなしのテストコマンドを掲載している。実際の依存関係は独立に確認していない。

## 実行条件

- READMEにはNode.jsの例とCloudflare Workers等の対象アダプターが記載されているが、必要なNode.js版や各環境の最低要件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Expressでは `import { expressMiddleware } from 'no-claude-middleware/express'` として読み込み、`app.use(expressMiddleware())` を登録する。Cloudflare Workerでは `workerHandler(request)` の戻り値があれば返し、なければ `fetch(request)` に進む。raw Nodeでは `withNodeBlock(handler)` でHTTPハンドラーを包む。これらはREADMEに掲載された手順で、実行確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
