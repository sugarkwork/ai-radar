---
name: "Sedum"
genre: "eval"
url: "https://github.com/sedum-dev/sedum"
flags: ["unverified"]
risk_notes: "READMEはpre-alphaと明記し、Windowsをexperimentalとしています。費用・速度の比較値はREADME記載の測定条件に基づく作者側の主張で、独立検証は確認していません。"
repo: "sedum-dev/sedum"
stars: 16
forks: 3
open_issues: 2
size_kb: 6167
language: "TypeScript"
created: "2026-09-19"
updated: "2026-12-02"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136816912818409615"]
fetched_at: "2026-12-26T21:56:27.088264+00:00"
---

# Sedum

## 出来ること

- TypeScriptのテスト内で自然言語の指示を使い、ブラウザ上の要素を探してクリック・入力したり、ページ内容に対する主張を判定したりできます。Playwrightのpageやexpect、通常のコードも同じテスト内で利用できます。READMEでは、TypeSafe Jevを既定の判断モデル、Cloudflare Clefを任意のテキストプロバイダーとして説明しています。

## 目的・背景

- READMEによると、Sedumは自然言語のブラウザテストをPRごとに実行する用途を想定し、各ステップでモデルを呼び出す方式の費用を抑えることを目指しています。費用・速度の比較はREADME記載の条件での作者側の報告です。

## 依存関係

- Node.js 20.19以降が必要です。既定のTypeSafe利用には認証情報が必要で、互換プロバイダーではAPIルートとAPIキー、Cloudflare Workers AI利用時にはアカウントIDと認証トークンを設定します。ブラウザー実行にはChromiumをインストールする場合があります。

## 実行条件

- READMEはLinuxとmacOSをverified、Windowsをexperimentalとしています。初期設定後、例として `npx sedum run tests/example.test.ts --headed` でテストを実行できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20.19以降を用意し、プロジェクトで `npm init -y`、`git init`、`npm install -D sedum-cli` を実行します。続けて `npx sedum init` を実行し、必要なら `npx sedum browsers install chromium` を実行します。.env.exampleを.envにコピーしてプロバイダー認証情報を設定し、`npx sedum run tests/example.test.ts --headed` で起動します。

## 変更履歴

- 2026-12-26: 初回登録
