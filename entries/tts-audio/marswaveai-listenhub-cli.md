---
name: "ListenHub CLI"
genre: "tts-audio"
url: "https://github.com/marswaveai/listenhub-cli"
repo: "marswaveai/listenhub-cli"
license: "MIT"
stars: 66
language: "HTML"
created: "2026-04-04"
updated: "2026-12-02"
forks: 5
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 551
archived: false
flags: ["unverified"]
risk_notes: "ListenHubのAPI利用料金、利用上限、アカウント要件の詳細は添付READMEから確認できない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/wuyi_ai/status/2130932528609722378"]
fetched_at: "2026-12-10T08:33:19.082324+00:00"
---

# ListenHub CLI

## 出来ること

- ListenHubのCLIとして、ポッドキャスト、テキスト読み上げ、解説動画、スライド、画像、音楽、動画などの作成や、作成物の一覧・取得を提供するとREADMEに記載されています。これはREADMEの機能説明であり、個別の生成品質や実行結果を独立に確認したものではありません。

## 目的・背景

- ListenHubのAPIをターミナルから利用するためのコマンドラインインターフェースです。SDK `@marswave/listenhub-sdk` を基盤にするとREADMEに記載されています。

## 依存関係

- Node.js 20以上が必要です。グローバルインストールにはnpmを使います。

## 実行条件

- ブラウザーを開くOAuthログイン、またはOpenAPIキーで認証します。キーは環境変数 `LISTENHUB_API_KEY` またはCLIの設定コマンドで指定できます。サービス側の料金や利用上限などは添付READMEでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install -g @marswave/listenhub-cli` でインストールします。
2. `listenhub auth login` でブラウザー認証します。
3. 例として `listenhub podcast create --query "AI agent trends in 2026" --mode quick` でポッドキャスト作成を開始します。

## 変更履歴

- 2026-12-10: 初回登録
