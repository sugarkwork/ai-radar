---
name: "Pixel Art Lospec Palettes"
genre: "image-gen"
url: "https://github.com/thalismind/comfyui-pixel-art-lospec"
repo: "thalismind/comfyui-pixel-art-lospec"
license: "Apache-2.0"
stars: 4
language: "Python"
created: "2026-12-15"
updated: "2026-12-15"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 55
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/dextune/status/2136975357345501515"]
fetched_at: "2026-12-27T13:35:10.260296+00:00"
---

# Pixel Art Lospec Palettes

## 出来ること

- Lospecのパレットをスラッグ（例: `sweetie-16`）またはURLで読み込み、Lospecの順序を保って重複色を除いた`#rrggbb`形式の色リスト、スウォッチ画像、Lospec掲載のパレット名と作者情報を出力する。READMEでは、色リストをPixel Art NodesのPixel Art Paletteノードに接続し、サンプラーの色をパレットに制限する例を案内している。

## 目的・背景

- READMEによると、Lospecからパレットを取得するネットワーク処理をPixel Art Nodes本体から分けたパック。取得したパレットはComfyUIのユーザーデータ領域とメモリにキャッシュする。

## 依存関係

- READMEではComfyUI以外の追加依存は不要としている。例のワークフローにはPixel Art Nodesとそのモデルが必要。

## 実行条件

- README記載の導入方法はComfyUI ManagerまたはComfy Registryで「Pixel Art Lospec Palettes」を検索する方法と、リポジトリを`ComfyUI/custom_nodes/`へcloneする方法。パレット取得時はLospecの公開APIへHTTPSリクエストを行う。起動時やワークフロー読み込み時には取得せず、未キャッシュのパレットをノードが実行するときに取得する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載の方法でパックをComfyUIへ導入する。2. Pixel Art Lospec Paletteノードの`palette`にLospecのスラッグまたはパレットURLを指定する。3. `hex`出力をPixel Art Paletteの`custom_hex`へ接続し、`source`を`custom`に設定する。スウォッチ画像はPreview Imageへ接続できる。

## 変更履歴

- 2026-12-27: 初回登録
