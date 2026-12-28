---
name: "ApplyZen"
genre: "other"
url: "https://github.com/Jyndr/ApplyZen"
repo: "Jyndr/ApplyZen"
license: "MIT"
stars: 2
language: "TypeScript"
created: "2026-12-22"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 11416
archived: false
flags: ["unverified"]
risk_notes: "READMEは1.0.0 betaについて、検出・文脈理解・検索・AI回答品質・全体精度に大幅な改善が必要と説明しています。入力や添付ファイルを送信前に確認してください。プロフィールとAPIキーはブラウザープロファイル内に保存されますが、パスワード暗号化はなく、入力後はウェブサイトが値やファイルを読めるとREADMEに記載されています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137553173829366113"]
fetched_at: "2026-12-28T15:12:08.219650+00:00"
---

# ApplyZen

## 出来ること

- PDF・DOCX・TXTの履歴書を取り込み、抽出内容を確認・編集できます。元ファイルを保持し、対応するサイトでは添付できます。確認済みプロフィールや承認済み回答を認識済みフォームへ入力し、AIプロバイダーに残りの質問の草案作成を依頼できます。AI回答の自動入力を無効にすると、挿入前に草案を確認できます。

## 目的・背景

- 求人・インターン応募フォームへの反復入力を減らすための、初期段階のChrome拡張です。READMEは1.0.0 betaについて、フィールド検出、文脈理解、検索、AI回答品質、全体精度に改善が必要と説明しています。

## 依存関係

- AI支援を使う場合は、Gemini、OpenAI、OpenRouterのいずれかのプロバイダー接続とAPIキーが必要です。プロバイダーごとに料金と利用枠が異なるとREADMEにあります。

## 実行条件

- ソースからの導入にはデスクトップ版Chrome、Node.js 24、npmを使用します。リポジトリで `npm ci` と `npm run build` を実行し、Chromeの拡張機能画面でDeveloper modeを有効にして `dist/` をLoad unpackedで読み込みます。初回設定ではプロバイダー接続が必要ですが、設定後は応募情報の共有をオフにしてローカル自動入力を使えます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. デスクトップ版Chrome、Node.js 24、npmを用意します。2. リポジトリで `npm ci`、`npm run build` を実行します。3. `chrome://extensions` でDeveloper modeを有効にし、Load unpackedから `dist/` を選びます。4. 応募フォームを開いてツールバーからApplyZenを起動し、初回設定でプロフィールとプロバイダーを設定します。5. 入力内容と添付ファイルを確認してから応募サイト上で送信します。

## 変更履歴

- 2026-12-28: 初回登録
