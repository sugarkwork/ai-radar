---
name: "SOG Gaussian Splat I/O for Blender"
genre: "3d-motion"
url: "https://github.com/ollihuttunen/blender-sog-io"
repo: "ollihuttunen/blender-sog-io"
stars: 2
forks: 0
open_issues: 0
size_kb: 46
language: "Python"
created: "2026-12-13"
updated: "2026-12-13"
archived: false
license: "GPL-3.0"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134475833335222776"]
fetched_at: "2026-12-21T11:01:22.158527+00:00"
---

# SOG Gaussian Splat I/O for Blender

## 出来ること

- Blender 5.3+ に PlayCanvas SOG v2/v3 を読み込み、Gaussian Splat PLY または SOG に書き出す拡張。作者によると、読み込んだ点群は Blender のネイティブ Gaussian splat として扱え、Geometry Nodes、レンダリング、Spreadsheet を利用できる。ストリーム／LOD SOG と SOGS v1 は非対応。SOG v3 の SH band 4、blind、extras は保持されず、opacity は読み込み時に上限 1.0 に制限される。

## 目的・背景

- 作者は Blender の SOG 読み込みと splat 書き出しの不足を補うために開発したと説明している。PlayCanvas とは独立した実装。性能値は作者による測定であり、独立検証は未確認。

## 依存関係

- README によると Python と NumPy を使用し、外部バイナリは不要。WebP は Blender の画像 I/O を使用する。通常の Python でのコーデックテストには NumPy と Pillow が必要。ライセンスは GPL-3.0-or-later。

## 実行条件

- Blender 5.3+。SOG v3 の単一 .sog または meta.json フォルダ、SOG v2 を読み込み可能。PLY の読み込みは Blender 標準機能を使用する。書き出し時にはモディファイアが適用される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releases から sog_io-x.y.z.zip を取得し、展開せず Blender ウィンドウにドラッグしてインストールを確認する。Preferences → Get Extensions → Install from Disk からも導入できる。
2. .sog をビューポートまたは Outliner にドラッグする。File → Import → SOG Gaussian Splats では meta.json も選択できる。
3. 必要に応じて点群を編集する。
4. File → Export → SOG Gaussian Splats または Gaussian Splat PLY を選ぶ。座標設定は Auto が読み込み時の Z-up 回転を戻す。SOG は既定で v3、旧ビューア向けに v2 を選択できる。

## 変更履歴

- 2026-12-22: 初回登録
