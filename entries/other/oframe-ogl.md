---
name: "OGL"
genre: "other"
url: "https://github.com/oframe/ogl"
repo: "oframe/ogl"
license: "unknown"
stars: 4804
language: "JavaScript"
created: "2018-05-25"
updated: "2025-04-13"
forks: 254
open_issues: 27
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 29139
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2132406823734882453"]
fetched_at: "2026-12-26T21:15:57.952472+00:00"
---

# OGL

## 出来ること

- READMEでは、WebGLを使って独自シェーダーを含む描画を組み立てるための、小さく抽象化の少ないライブラリと説明されています。カメラ、ジオメトリ、プログラム、メッシュ、テクスチャなどの構成要素があり、例として回転する立方体やフルスクリーンシェーダーを掲載しています。

## 目的・背景

- READMEによると、抽象化を抑えてネイティブWebGLと併用しやすくし、ライブラリの理解・拡張やWebGL学習に役立てる設計です。ThreeJSと似たAPIを持つ一方、WebGLに密結合し機能を絞っています。

## 依存関係

- READMEでは依存関係なしと説明されています。Mathコンポーネントはgl-matrixの拡張と記載されていますが、READMEは同コンポーネント自体に依存関係はないとしています。

## 実行条件

- JavaScriptのES modulesとして利用できます。npmまたはyarnで導入する方法、バンドラーやimport maps、CDNから読み込む方法がREADMEにあります。描画例はブラウザーのWebGLコンテキストとcanvasを使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトで `npm i ogl` または `yarn add ogl` を実行し、`ogl` から `Renderer`、`Camera`、`Transform`、`Box`、`Program`、`Mesh` などをimportします。READMEの例ではRendererとCameraを作成してcanvasをページに追加し、GeometryとProgramからMeshを作ってsceneに配置し、`requestAnimationFrame` 内で `renderer.render({ scene, camera })` を呼びます。独自シェーダーのコード例もREADMEに掲載されています。

## 変更履歴

- 2026-12-26: 初回登録
