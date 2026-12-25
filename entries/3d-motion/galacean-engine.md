---
name: "Galacean Engine"
genre: "3d-motion"
url: "https://github.com/galacean/engine"
flags: ["unverified"]
risk_notes: "元投稿のglTF対応は添付READMEでは確認できないため、本文の機能説明から省いた。"
repo: "galacean/engine"
stars: 5936
forks: 414
open_issues: 288
size_kb: 545204
language: "TypeScript"
created: "2020-12-08"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123634946321346769"]
fetched_at: "2026-12-25T08:40:32.340655+00:00"
---

# Galacean Engine

## 出来ること

- 2D/3D描画、アニメーション、物理、GUI、入力処理を扱える。ビジュアルエディターまたはTypeScriptコードで制作でき、HTML5とWeChatミニゲームを対象としている。

## 目的・背景

- Web・モバイル向けのリアルタイム制作を目的とするコンポーネント型エンジン。作者はエディターによるシーン制作と開発者によるロジック実装の連携を説明している。

## 依存関係

- コード利用ではnpmから@galacean/engineを導入する。リポジトリのクローンにはgit-lfs、ソースビルドにはNode.js 15.0.0以上、npm、PNPMがREADMEに指定されている。

## 実行条件

- コード例ではWebGLEngineとHTMLのcanvasを使用する。ソースビルドの前提条件はNode.js 15.0.0以上、npm、PNPM。OS別の対応条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- エディターを使う場合は公式Editorでテンプレートまたはシーンを作成する。コード利用では `npm install @galacean/engine` を実行し、canvasを指定してWebGLEngineを作成する。シーンにライト、カメラ、球体のMeshRendererを追加し、`engine.run()` で開始する。ソースからビルドする場合はクローン後に `pnpm install`、`npm run b:all` を実行する。

## 変更履歴

- 2026-12-25: 初回登録
