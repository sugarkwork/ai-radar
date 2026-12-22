---
name: "Oryn Works"
genre: "mcp-server"
url: "https://github.com/orynworks/orynworks"
flags: ["unverified"]
risk_notes: "READMEではメインネット契約の配備済みと公開サービスのローンチ待ちが併記されている。公開サービスの利用可否、決済実績、収益性は未確認。READMEはMITと記載するが、GitHubのライセンス判定はunknown。LICENSE本文は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "orynworks/orynworks"
stars: 2
forks: 0
open_issues: 0
size_kb: 3804
language: "TypeScript"
created: "2026-05-31"
updated: "2026-05-31"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/kanta13jp1/status/2134125427585409165"]
fetched_at: "2026-12-22T14:47:05.520093+00:00"
---

# Oryn Works

## 出来ること

- READMEによると、MCPサーバーや知識パックを公開し、Claude DesktopやCursorなどのMCPクライアントに導入する仕組み。x402経由のUSDC従量課金と決済記録を設計している。デモにはecho-debug、base-live-block、ens-resolver、github-trendingがある。

## 目的・背景

- AIエージェント向けの機能を発見・導入・呼び出しできる市場を構築する。作者は決済額の90%を提供者、10%をプロトコルに配分すると説明する。収益の実績は確認していない。

## 依存関係

- WebはNext.js、ゲートウェイはFastifyとx402、DBはNeon PostgresとDrizzle、コントラクトはSolidityとFoundry。認証にはSIWEとJWTを使用する。

## 実行条件

- Node 20以上、pnpm 9以上。contractsにはFoundryが必要。READMEの起動手順ではDATABASE_URL、共通のJWT_SECRET、WalletConnectのプロジェクトIDを設定する。公開サービスの稼働状況は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pnpm installを実行し、.env.exampleをapps/gateway/.envとapps/web/.env.localに、packages/contracts/.env.exampleを同ディレクトリの.envにコピーする。環境変数を設定後、pnpm db:migrate、pnpm devの順に実行する。README掲載のCLI例は npx orynworks install ens-resolver --client claude。実行確認は行っていない。

## 変更履歴

- 2026-12-22: 初回登録
