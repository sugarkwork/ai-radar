---
name: "world-kit"
genre: "3d-motion"
url: "https://github.com/iamnbutler/world-kit"
repo: "iamnbutler/world-kit"
stars: 60
forks: 6
open_issues: 2
size_kb: 57179
language: "Python"
created: "2026-11-28"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 39
commits_90d: 39
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/dextune/status/2131418742961700873"]
fetched_at: "2026-12-27T15:47:36.566623+00:00"
---

# world-kit

## 出来ること

- トップダウンのピクセルアートゲーム向けに、家、塀、地面、プロップ、建物への取り付け物、ランドマーク、植物、クリーチャーなど1,143点を収録。各ピースはBlenderで実行するPythonビルドスクリプトからGLBとメタデータを生成します。メタデータには接続点の位置・向き、レイヤー、遮蔽、フェード領域などが含まれます。GLBはGodot、Unity、three.jsなどのglTFローダーで利用できるとREADMEにあります。

## 目的・背景

- 同じカメラ設定とピクセル描画工程に合わせたピースを組み合わせ、統一感のある町を作るためのキットです。READMEには、シード値からキットのピースを使って城壁のある市場町を生成する`gen/`も案内されています。

## 依存関係

- モデルの利用だけなら追加ツールは不要とREADMEに記載。ピースのビルドにはBlender 5.3.0とPython 3が必要です。プレビューにはBunも必要です。

## 実行条件

- Blender 5.3.0を正確に指定し、`blender`をPATHに置くか`BLENDER=…`で指定します。READMEは、他のBlender版ではGLBのバイト列が変わると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既成モデルは`export/<family>/*.glb`、ファミリー別メタデータは`export/<family>/kit.json`にあります。全体インデックスを作るには`make index`を実行します。再ビルドは`make build FAMILY=props`、全体チェックは`make check`。プレビューする場合は一度`bun install`を実行してから`make preview`を使います。

## 変更履歴

- 2026-12-27: 初回登録
