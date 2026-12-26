---
name: "Super FURU AI 4コマシステム"
genre: "image-gen"
url: "https://github.com/FURUYAN1234/nano-banana-pro"
repo: "FURUYAN1234/nano-banana-pro"
license: "MIT"
stars: 26
language: "JavaScript"
created: "2026-01-22"
updated: "2026-12-25"
forks: 5
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 302232
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:27:57.907812+00:00"
---

# Super FURU AI 4コマシステム

## 出来ること

- キャラクター資料と題材から台本・演技・カメラ・画像用の指示を組み立て、各工程を作者が確認・編集できる漫画制作支援アプリ。READMEでは、カラー・白黒の自由配置4～8コマ、全自動での工程進行、キャラクター・小道具・背景のページ間引き継ぎ、PNG＋JSON保存を説明している。公開デモは通常の1ページ制作に対応し、MCPで複数ページを制作するにはローカルアプリとMCP接続が必要とされる。

## 目的・背景

- READMEでは、多人数の人物整合性、物語に沿った働きかけと反応、奥行きのある構図を重視し、作者の入力から画像化までの演出判断の一部をAIが支援すると説明している。これは作者による機能・狙いの説明で、独立した品質評価ではない。

## 依存関係

- APIによる生成にはインターネット接続とプロバイダーのAPIキーが必要で、外部API料金は別途。Windows版は初回起動時に必要なNode.js実行環境をランチャーが公式配布元から取得するとREADMEに記載。

## 実行条件

- README記載のWindows導入手順: `nano-banana-pro-main.zip` 全体を展開し、展開先アプリフォルダー直下の `start_app.bat` をダブルクリックする。初回導入後はデスクトップのショートカットから起動。開発時はソースフォルダーで `npm ci`、`npm run dev` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Windows用アプリZIPを展開する。2. 展開したアプリフォルダー直下の `start_app.bat` をダブルクリックする。3. API生成を使う場合はインターネット接続とプロバイダーのAPIキーを用意する。MCPで複数ページ制作を行う場合は、ローカルアプリとMCP接続を使う。

## 変更履歴

- 2026-12-26: 初回登録
