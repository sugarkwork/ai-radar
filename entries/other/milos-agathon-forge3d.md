---
name: "forge3d"
genre: "other"
url: "https://github.com/milos-agathon/forge3d"
repo: "milos-agathon/forge3d"
license: "MIT"
stars: 912
language: "Rust"
created: "2025-07-30"
updated: "2026-12-30"
forks: 88
open_issues: 10
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 297784
archived: false
flags: ["unverified"]
risk_notes: "READMEはオープンソースコアをApache-2.0 OR MITとし、MapPlate合成・ベクター出力・建物インポートパイプラインには商用ライセンスキーが必要としている。Pro機能の価格や詳細条件はREADMEに記載なし。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2126050862237638725"]
fetched_at: "2026-12-31T10:49:43.534588+00:00"
---

# forge3d

## 出来ること

- Pythonから実標高データを使い、地形のパストレース描画や地図出力を行う。READMEはグローバルイルミネーション、地形影、PBR素材、水・反射、雲影、AOV/EXR、GeoTIFFやNumPy DEMのスナップショット、ラスター・ベクターオーバーレイ等を機能として挙げる。地形の高さや土地被覆クラスを表すラスター描画スタイルは、凡例ラベルと範囲を返し、欠損セルを空のまま扱うと説明されている。

## 目的・背景

- Pythonワークフローで実標高データから高解像度の地形図・地図を作るためのRust + WebGPUレンダラー。地形、ラスター・ベクターデータ、地図要素を一つのシーンで扱う構成がREADMEに示されている。

## 依存関係

- READMEのクイックスタートは `forge3d[datasets]` のインストールを記載。レンダリング基盤はRust + WebGPU。詳細なOS別依存関係やGPU要件はREADMEに記載なし。

## 実行条件

- READMEのバッジはPython 3.10+を示す。サンプル標高データを取得する例では `forge3d[datasets]` を使う。Pro機能（MapPlate合成、ベクター出力、建物インポートパイプライン）はライセンスキーが必要。OS・GPU・ドライバー要件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install "forge3d[datasets]"` を実行し、Pythonで `import forge3d as f3d`、`dem_path = f3d.fetch_dem("rainier")` とする。`f3d.open_viewer_async(terrain_path=dem_path, width=1440, height=900)` のコンテキスト内で `set_z_scale`、`set_orbit_camera`、`set_sun` を設定し、`viewer.snapshot("rainier.png", width=1920, height=1080)` で画像を保存する。READMEはこの例が `rainier.png` に1920×1080画像を保存すると説明している。

## 変更履歴

- 2026-12-31: 初回登録
