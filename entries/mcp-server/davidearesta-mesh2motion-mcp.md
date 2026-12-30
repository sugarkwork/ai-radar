---
name: "Mesh2Motion MCP"
genre: "mcp-server"
url: "https://github.com/DavideAresta/mesh2motion-mcp"
repo: "DavideAresta/mesh2motion-mcp"
license: "unknown"
stars: 2
language: "TypeScript"
created: "2026-10-23"
updated: "2026-10-23"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 541
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/cutetoxicguy/status/2138394711006314573"]
fetched_at: "2026-12-30T23:33:30.560986+00:00"
---

# Mesh2Motion MCP

## 出来ること

- MCPクライアントからMesh2Motionアプリを操作し、静的モデルの読み込み、骨格テンプレートの選択、関節位置の調整、スキンのバインド、アニメーション確認、GLBまたはFBXの書き出しを行えるとREADMEに記載されている。人型リグには178クリップがあるとの説明もある。関節名と座標グリッドを付けたスクリーンショット、固定カメラで複数フレームをまとめるアニメーションシート、人型Tポーズ向けの関節自動配置、左右ミラー編集、ウェイトプレビュー、同じリグ向けの追加アニメーション読み込み、Unity・Unreal向けFBXプリセットも記載されている。機能の記述はREADMEに基づき、独立した動作確認はしていない。

## 目的・背景

- READMEによると、Mesh2Motionはブラウザー上で動作するアプリで、このMCPサーバーはPlaywrightとヘッドレスChrome/Chromiumを介してアプリを操作する。アプリを再実装せず、`window.m2m`ブリッジ経由でエンジンの処理を呼び出す構成と説明されている。

## 依存関係

- Node.js 20以上、npm、git、Chromium系ブラウザーが必要。ChromeまたはEdgeがない場合、PlaywrightのChromiumをセットアップ時またはサーバー起動時にダウンロードする設定が既定。最小構成のLinuxではChromiumのシステムライブラリが必要な場合がある。`reweight_with_blender`には任意でBlenderが必要で、READMEでは4.0でテストしたと記載されている。

## 実行条件

- README記載の基本手順は`npm install`、続けて`npm run setup`。setupはサーバーをコンパイルし、Mesh2Motionを取得・ビルドしてブラウザーを確認する。MCPクライアントへの登録例としてClaude CodeとClaude Desktopなどが掲載されている。WebGLはSwiftShaderによりGPUなしでも動作するとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのディレクトリで`npm install`、続けて`npm run setup`を実行する。セットアップ後、READMEの設定例に沿ってMCPクライアントに`dist/index.js`を登録し、`load_model`でモデルを読み込む。骨格選択、関節調整、`bind_skin`の後にアニメーションを確認し、`export`でGLBまたはFBXを書き出す。READMEには一連の処理を試す`npm run smoke`も掲載されている。

## 変更履歴

- 2026-12-30: 初回登録
