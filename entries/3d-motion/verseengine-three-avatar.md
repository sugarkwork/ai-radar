---
name: "three-avatar"
genre: "3d-motion"
url: "https://github.com/VerseEngine/three-avatar"
repo: "VerseEngine/three-avatar"
license: "MIT"
stars: 31
language: "TypeScript"
created: "2023-02-23"
updated: "2023-07-11"
forks: 10
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12204
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能の実用性や再現性は独立に確認していません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2136930551508480178"]
fetched_at: "2026-12-27T03:43:42.752526+00:00"
---

# three-avatar

## 出来ること

- three.js向けのアバターシステムです。READMEではVRM/VRoidおよびReady Player Meの読み込み、Mixamoアニメーションの再生、VR向け頭部同期、差し替え可能な衝突判定・リップシンク・IK、手元ミラー表示が挙げられています。

## 目的・背景

- アバターをthree.jsアプリケーションに組み込み、アニメーションや操作関連の機能を扱うためのリポジトリです。READMEは対象を「Avatar system for three.js」と説明しています。

## 依存関係

- READMEのnpm導入例では `@verseengine/three-move-controller`、`@verseengine/three-touch-controller`、`@verseengine/three-xr-controller`、`@verseengine/three-avatar` をインストールします。使用例は `three` と `@pixiv/three-vrm` もimportしています。

## 実行条件

- npmまたはES Modules CDNでの導入例があります。READMEの使用例はJavaScript/TypeScript形式で、three.jsのrenderer、scene、cameraを使います。必要なNode.js・ブラウザーのバージョンはREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、npmで各パッケージを導入します。Mixamoから取得したFBXアニメーションのパスを用意し、未ロードなら `preLoadAnimationData` を呼び出します。アバターファイルをfetchして `Uint8Array` にし、`createAvatar` に渡します。アバターをコンテナへ追加し、描画ループ内で `tick` を呼び出します。

## 変更履歴

- 2026-12-27: 初回登録
