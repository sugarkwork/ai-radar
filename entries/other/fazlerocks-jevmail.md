---
name: "Jevmail"
genre: "other"
url: "https://github.com/fazlerocks/jevmail"
repo: "fazlerocks/jevmail"
license: "MIT"
stars: 112
language: "TypeScript"
created: "2026-09-19"
updated: "2026-09-19"
forks: 8
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 215
archived: false
flags: ["unverified"]
risk_notes: "READMEのOAuthリダイレクトURIとアプリのアクセス先は取得資料内で非公開化されており、その箇所の手順は確認できない。READMEによるとGateway無料枠は5分間に5回で、1,000件を約1分で処理するにはクレジット購入が必要。記載された処理時間・費用は独立実測ではない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122321417974727144"]
fetched_at: "2026-12-22T01:23:32.048297+00:00"
---

# Jevmail

## 出来ること

- READMEでは、Gmailのメールを「返信が必要」「更新情報」「プロモーション」「営業」「スパム」の5分類に振り分け、緊急度を1〜5で付けるアプリと説明されている。Jevの分類結果と確率を保存し、利用者の修正は元の判定と分けて保存するとのこと。メール取得にはgmail.readonlyスコープを使い、分類・修正データはローカルSQLiteに保存するとREADMEに記載されている。

## 目的・背景

- READMEによると、文章生成型のLLMではなく、選択肢・スコア・真偽値を返すJevをメール分類に使い、プロンプト作成やJSON修復を避ける設計。1,000通を約1分、約3セントで分類できるという数値もREADMEの作者記述であり、独立実測ではない。

## 依存関係

- README記載のスタックはNext.js 16、Auth.js、Drizzle + SQLite、AI SDK 7、Motion、shadcn/ui、Tailwind 4。Jev呼び出しにVercel AI Gatewayを使う。

## 実行条件

- Node.js 22.18以上、pnpm、Googleアカウント、Vercelアカウントが必要とREADMEに記載。Google CloudでGmail APIを有効化し、OAuthクライアントを用意する。Vercel AI GatewayのAPIキーも必要。Google OAuthのTestingモードではリフレッシュトークンが7日で失効し、週ごとの再認証が必要とREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: Google Cloudでプロジェクトを作成しGmail APIを有効化、OAuth同意画面をTestingに設定してテストユーザーを追加し、WebアプリのOAuthクライアントを作成する。Vercel AI GatewayでAPIキーを作成する。続いて `git clone https://github.com/fazlerocks/jevmail`、`cd jevmail`、`pnpm install`、`.env.example`を`.env.local`へコピーしてAUTH_SECRET、Googleクライアント情報、Gatewayキーを設定し、`pnpm dev`を実行する。画面でサインインしてFetch emailsを押す。README資料ではOAuthリダイレクトURIとアプリのアクセス先が非公開化されているため、その値は確認できない。

## 変更履歴

- 2026-12-22: 初回登録
