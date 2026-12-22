---
name: "PBR Surface Library"
genre: "link-asset"
url: "https://github.com/corysimmons/pbr"
flags: ["unverified"]
risk_notes: "投稿にある「51 families of periodic fields」「4096 × 4096 on CUDA」での生成方法は、確認したREADMEでは裏付けられません。生成方式は未確認です。"
repo: "corysimmons/pbr"
stars: 25
forks: 5
open_issues: 0
size_kb: 20175
language: "JavaScript"
created: "2026-12-18"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134982238873817361"]
fetched_at: "2026-12-21T20:23:50.498544+00:00"
---

# PBR Surface Library

## 出来ること

- READMEによると、10カテゴリ・667種類のタイル可能なPBR素材を、WebGL 2の3Dビューアで閲覧し、Unreal Engine、Blender/glTF、DirectX向けまたは元のマップとして書き出せます。各素材に1K・2K・4K版と各サイズの16-bit height mapがあります。

## 目的・背景

- ゲームや3D制作で使う素材ライブラリです。READMEには、素材の物理スケール、タグ、ビューアプリセット、表面測定値を含むmaterial.jsonと、読み取り専用JSON APIの説明があります。

## 依存関係

- README記載の一括ダウンローダーはPython 3.9以上と標準ライブラリを使用します。バッチ書き出しはNode 22.19以上とPython 3.9以上が必要です。コンタクトシート作成にはPillow 9.1以上が必要です。

## 実行条件

- ビューアの3D表示にはWebGL 2が必要です。全素材のダウンロードは約94.58 GBで、READMEは空き容量100 GB（ZIPも保持する場合は195 GB）を案内しています。ローカルサイトをビルドする手順ではnpm ci、素材のダウンロード、npm run build、npm run previewを実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1素材を取得する場合はビューアでExportを選び、形式を指定します。全667素材を取得する場合はREADME記載のdownload.pyを保存し、同じディレクトリで `python3 download.py` を実行します。特定カテゴリだけなら `--kind`、一覧確認なら `--list` を指定できます。

## 変更履歴

- 2026-12-22: 初回登録
