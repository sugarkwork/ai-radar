---
name: "Threedog.js"
genre: "coding-agent"
url: "https://github.com/penstic123-code/Threedog.js-Game-Engine"
repo: "penstic123-code/Threedog.js-Game-Engine"
license: "MIT"
stars: 45
language: "JavaScript"
created: "2026-10-31"
updated: "2026-12-20"
forks: 5
open_issues: 1
commits_30d: 21
commit_cadence: "daily"
commits_90d: 100
size_kb: 95162
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132807899118231697"]
fetched_at: "2026-12-26T09:53:52.166801+00:00"
---

# Threedog.js

## 出来ること

- JavaScriptとThree.jsでブラウザーおよびWindows向けゲームを作るエンジン。時間、入力、アセット、セーブ、物理、ワールド管理などの共通システムを扱い、CLI/MCPツールからプロジェクトの起動、キー入力、ゲーム時間の進行、状態確認、スクリーンショット取得、シナリオの合否判定を行えるとREADMEに記載されています。インブラウザーエディターも案内されています。

## 目的・背景

- READMEでは、AIエージェントが通常のJavaScriptとThree.jsを使ってゲームを作り、実行結果を検査・デバッグできるようにするエンジンと説明されています。機能や作例、所要時間に関する説明はリポジトリ作者の記載で、独立した動作検証ではありません。

## 依存関係

- ゲーム作成手順では `threedog`、`three@~0.187.0`、開発依存として `@threedog/tools` をインストールし、PlaywrightのChromiumを導入します。

## 実行条件

- README記載のNode.js条件は20.19以降の20系、または22.12以降です。既定のプロジェクトテンプレートはWebGPU、`--webgl`指定ではWebGLとGLSLを使います。README上部ではThree.js 0.187、WebGPU/WebGL2対応を掲げています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 空のフォルダーで `npm init -y`、`npm install threedog three@~0.187.0`、`npm install -D @threedog/tools`、`npx playwright install chromium`、`npx threedog init`、`npm install` を実行し、`npm run dev` で起動します。ターミナルに表示されたアドレスをブラウザーで開きます。

## 変更履歴

- 2026-12-26: 初回登録
