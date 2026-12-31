---
name: "blender-stable-diffusion-render"
genre: "3d-motion"
url: "https://github.com/neph1/blender-stable-diffusion-render"
repo: "neph1/blender-stable-diffusion-render"
license: "GPL-3.0"
stars: 23
language: "Python"
created: "2024-02-12"
updated: "2024-10-05"
forks: 3
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 77
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・手順は作者による説明で、実機での動作や再現性は未確認です。READMEにはBlenderのsubdivisionがベイクで考慮されない制限が記載されています。依存関係、対応Blender版、OS、追加の実行条件はREADMEに記載がありません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138311651518717988"]
fetched_at: "2026-12-30T23:44:47.035167+00:00"
---

# blender-stable-diffusion-render

## 出来ること

- 既存オブジェクトのUV座標を保持したまま、Stable Diffusionで生成した画像をテクスチャとしてベイクするBlenderアドオンです。READMEではAutomatic1111とComfyUIのバックエンドに対応すると説明されています。

## 目的・背景

- 生成画像を既存の3Dオブジェクトに投影し、UVマップへベイクして、テクスチャ付きオブジェクトをBlenderのシーンで利用する方法を提供します。READMEは、カメラから見えない面は生成・描画されず、カメラ調整や別パスが必要になり得ること、subdivisionをベイクで考慮しないことを制限として挙げています。

## 依存関係

- READMEはStable DiffusionのAutomatic1111またはComfyUIバックエンドを利用するとしています。追加の依存パッケージや各バックエンドの接続条件は記載されていません。

## 実行条件

- READMEに記載された手順は、sd_renderフォルダをアドオンとしてインストールし、オブジェクトにマテリアルを追加してUV展開、Viewerノードで深度を表示してレンダー・保存、カメラを調整し、RenderタブのStable Diffusion RenderパネルからRenderを実行する流れです。scribbleなど別のControlNetを使う例ではViewerノードを追加して通常表示にする、とREADMEにあります。バックエンド切替後は設定プロパティ更新のため再起動が必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `sd_render`フォルダをダウンロードしてBlenderアドオンとしてインストールします。
2. オブジェクトにマテリアルを追加し、UVマップを展開します。
3. Viewerノードを設定して深度をレンダーし、結果を保存します。別のControlNetを使う場合はREADMEのscribble例を参照します。
4. カメラを調整して投影範囲を確保し、RenderタブのStable Diffusion RenderパネルでRenderを実行します。

## 変更履歴

- 2026-12-31: 初回登録
