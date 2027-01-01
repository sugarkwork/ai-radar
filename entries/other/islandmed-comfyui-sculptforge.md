---
name: "ComfyUI-SculptForge"
genre: "other"
url: "https://github.com/islandmed/ComfyUI-SculptForge"
repo: "islandmed/ComfyUI-SculptForge"
stars: 3
forks: 3
open_issues: 0
size_kb: 63
language: "Python"
created: "2026-10-22"
updated: "2026-10-22"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138752254391820389"]
fetched_at: "2027-01-01T00:59:25.248281+00:00"
---

# ComfyUI-SculptForge

## 出来ること

- ComfyUI内でメッシュのボクセルリメッシュ、デシメート、サブディビジョン、LOD生成、形式変換、画像からのベースメッシュやレリーフ生成を行うノード群です。READMEにはGLB、FBX、USDA/USDZ、OBJ、STL、PLYへのエクスポートが記載されています。

## 目的・背景

- ComfyUIのグラフで生成・入力したメッシュを、彫刻やゲーム、VFX向けに処理するためのノードを提供します。これらの用途表現はREADMEの説明です。

## 依存関係

- ノードは外部の `sculptforge-cli` を実行し、READMEではComfyUIへのPython依存関係は追加しないと説明されています。SculptForge本体のインストールが必要です。

## 実行条件

- READMEではWindows、macOS、Linux向けのSculptForge配布物またはソースビルドを案内しています。ComfyUIを再起動するとノードが表示されます。画像膨張はCPUで実行できる例が記載されています。Hunyuan3D 2.1を使う例にはチェックポイントとGPUが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のSculptForge Releasesから本体を導入します。2. ComfyUI-Managerの「Install via Git URL」に `https://github.com/islandmed/ComfyUI-SculptForge` を指定するか、リポジトリを `ComfyUI/custom_nodes` にcloneします。3. ComfyUIを再起動し、SculptForgeカテゴリのノードを使います。

## 変更履歴

- 2027-01-01: 初回登録
