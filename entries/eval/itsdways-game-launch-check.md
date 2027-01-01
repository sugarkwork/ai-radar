---
name: "Game Launch Check"
genre: "eval"
url: "https://github.com/itsdways/game-launch-check"
repo: "itsdways/game-launch-check"
license: "MIT"
flags: ["unverified"]
risk_notes: "READMEの手順・機能説明に基づく登録で、独立した実機検証はしていません。チェック対象はページ読み込みと設定した操作までで、flowなしではゲームプレイを確認せず、性能・セキュリティスキャナーでもありません。"
stars: 0
forks: 0
open_issues: 0
size_kb: 149
language: "JavaScript"
created: "2026-12-29"
updated: "2026-12-30"
archived: false
commits_30d: 20
commits_90d: 20
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/BeyondTheBoxCN/status/2138432449374035990"]
fetched_at: "2027-01-01T21:53:41.274668+00:00"
---

# Game Launch Check

## 出来ること

- 新しいヘッドレスブラウザーで指定URLを開き、入口ページ、同一オリジンへの失敗リクエスト、未捕捉JavaScriptエラーを確認します。任意で、指定セレクターを使って開始・保存・再読み込み・再開の操作も試せます。保存データのアップグレード確認では、同一オリジンの2つのURLと同じブラウザーコンテキストを使い、合成チェックポイントが復元されたことを最終アサーションで確認します。

## 目的・背景

- ブラウザーゲームのリリース前スモークテスト用ツールです。READMEは、保存データのアップグレード確認について、itch.ioやGodotフォーラムで報告された問題を動機として挙げていますが、報告には異なる構成が含まれ、単一のプラットフォーム全体の不具合を示すものではないと説明しています。

## 依存関係

- Node.js 20以上が必要です。READMEのクイックスタートでは`npm ci`と`npx playwright install chromium`を実行します。Chromium以外にWebKitまたはFirefoxも選べますが、対応するPlaywrightブラウザーの事前インストールが必要です。

## 実行条件

- README記載の基本手順は、依存関係とChromiumをインストールし、`node check.mjs https://your-game.example`を実行します。操作フローは`flow.json`に`click`または`visible`のステップとして指定します。確認はページ読み込みと設定した操作までで、遅れて発生する問題には可視要素のアサーションが必要な場合があります。Chromium/WebKitのビルドは、実機固有のChrome/Safari検証の代わりにはなりません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 20以上を用意します。2. リポジトリで`npm ci`、`npx playwright install chromium`を実行します。3. `node check.mjs https://your-game.example`でページを確認します。4. 操作も確認する場合は`flow.json`を複製してセレクターを置き換え、URLとフローを指定して実行します。READMEの保存アップグレード手順では、所有するステージングサイトを使い、ビルド識別用マーカーと復元時だけ表示されるチェックポイントのセレクターを設定します。

## 変更履歴

- 2027-01-01: 初回登録
