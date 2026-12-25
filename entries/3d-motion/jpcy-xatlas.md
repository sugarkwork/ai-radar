---
name: "xatlas"
genre: "3d-motion"
url: "https://github.com/jpcy/xatlas"
repo: "jpcy/xatlas"
stars: 2669
forks: 289
open_issues: 50
size_kb: 17988
language: "C++"
created: "2018-07-11"
updated: "2024-06-16"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/Maxdkhye/status/2133561733608575184"]
fetched_at: "2026-12-25T03:42:29.947551+00:00"
---

# xatlas

## 出来ること

- メッシュからライトマップのベイクやテクスチャペイント向けの固有のUV座標を生成する。チャート生成とパッキングを個別に実行でき、解像度やテクセル尺度を調整して再生成できる。

## 目的・背景

- C++11のUVアトラス生成ライブラリ。thekla_atlasの独立したフォーク。Blender用アドオンとしての提供はREADMEに記載されていない。

## 依存関係

- ライブラリ自体に外部依存関係はない。既存ビルドへの統合には xatlas.cpp と xatlas.h が必要。Pythonバインディングは別リポジトリへのリンクが掲載されている。

## 実行条件

- READMEではWindowsのVisual Studio用ビルド手順とLinuxのPremake 5によるビルド手順を案内している。Linuxのビルド用パッケージは libgl1-mesa-dev、libgtk-3-dev、xorg-dev。WindowsではRelease構成を推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. xatlas::Create で空のアトラスを作成する。
2. xatlas::AddMesh でメッシュを追加する。
3. xatlas::Generate でチャートを生成・パラメータ化・配置する。
4. Atlas内の出力メッシュのUVチャネルを取得する。
5. xatlas::Destroy で解放する。

## 変更履歴

- 2026-12-25: 初回登録
