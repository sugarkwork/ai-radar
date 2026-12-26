---
name: "Oxylabs Web API"
genre: "rag"
url: "https://github.com/oxylabs/web-api"
repo: "oxylabs/web-api"
license: "unknown"
stars: 11
language: "unknown"
created: "2026-10-29"
updated: "2026-12-07"
forks: 3
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 16
size_kb: 281
archived: false
flags: ["unverified"]
risk_notes: "料金、無料試用の承認条件、利用上限はREADMEから確認できない。掲載されたPython例のAuthorizationヘッダー行は構文が崩れており、そのままでは実行できない可能性がある。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Tech_Ai_Alan/status/2123781626429866428"]
fetched_at: "2026-12-26T02:25:12.596250+00:00"
---

# Oxylabs Web API

## 出来ること

- READMEによると、Oxylabs Web APIはWeb検索とWebページ取得を行うREST API。`/search`は検索語からランキング付きの結果を返し、`/scrape`はURLのページ内容をMarkdown、HTML、JSON、スクリーンショット等で取得する。READMEではJavaScript描画、トラフィックチャレンジ対応、プロキシローテーション、地域指定もサービス側で扱うと説明している。これらは提供元の説明で、独立した動作確認はしていない。

## 目的・背景

- AIエージェントやLLMパイプラインで、検索結果から対象ページを選び、ページ本文を取得するための開発者向け資料。READMEは検索結果の短いスニペットだけでは正確な分析に不十分な場合があり、`/scrape`で本文を取得する流れを案内している。

## 依存関係

- READMEのPython例は`requests`と`OXYLABS_WEB_API_KEY`環境変数を使用する。別途インストール手順や依存バージョンの記載は確認できない。

## 実行条件

- READMEではOxylabsダッシュボードでWeb APIインスタンスを作成してAPIキーを取得し、Bearerトークンとして認証する手順を説明している。APIキーが必要。料金、無料試用の承認条件、利用上限、カード要否はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ダッシュボードでWeb APIインスタンスを作成し、APIキーを環境変数`OXYLABS_WEB_API_KEY`に設定する。 2. `POST https://webapi.oxylabs.io/v1/search`へ検索クエリを送る。 3. 結果中のURLを選び、`POST https://webapi.oxylabs.io/v1/scrape`へ`{"url":"対象URL","output":["markdown"]}`を送って本文を取得する。READMEにはcurlとPythonの例があるが、Python例のAuthorizationヘッダー行は提示された本文上で構文が崩れているため、要修正。

## 変更履歴

- 2026-12-26: 初回登録
