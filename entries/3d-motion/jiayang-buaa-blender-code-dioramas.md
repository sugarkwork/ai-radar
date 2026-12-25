---
name: "Blender Code Dioramas"
genre: "3d-motion"
url: "https://github.com/JiaYang-BUAA/blender-code-dioramas"
repo: "JiaYang-BUAA/blender-code-dioramas"
stars: 13
forks: 4
open_issues: 0
size_kb: 40134
language: "Python"
created: "2026-11-29"
updated: "2026-11-29"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133623264031478048"]
fetched_at: "2026-12-25T02:26:16.368993+00:00"
---

# Blender Code Dioramas

## 出来ること

- 16種類のミニチュア景観をPythonコードから生成する。シーンごとのソース、草稿・高品質レンダリング、2Dテクスチャ生成、アニメーションとAndroid Live Photoの作成手順を提供する。Releasesにはテクスチャをパックした.blend集とAndroid Live Photo集が案内されている。

## 目的・背景

- 外部3Dモデルやダウンロードしたテクスチャ、HDRIを使わず、空のBlenderシーンから形状、材質ノード、看板、照明、カメラを構築する作例集。飛び出す絵本、峡谷の橋、雪夜の温泉旅館などを収録する。

## 依存関係

- Blender 5.2 LTSまたはBlender 5.xのCycles APIと互換性のある版、Python 3.10以上、Pillow。FFmpegはtools/でアニメーションやAndroid Live Photoを封装する場合に必要とされる。

## 実行条件

- BlenderをPATHに追加するか、--blenderで実行ファイルを指定する。Windows向けの既定フォントを使用し、macOS/Linuxではフォント回退処理を用意する。DIORAMA_FONT_ZHとDIORAMA_FONT_LATINでフォントを指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、ディレクトリ内で `pip install -r requirements.txt` を実行する。`python run_scene.py --list` で一覧を確認し、`python run_scene.py 01 --mode draft` で草稿を生成する。高品質版は `python run_scene.py 01 --mode final`。テクスチャだけなら `python run_scene.py 01 --textures-only` を使う。

## 変更履歴

- 2026-12-25: 初回登録
