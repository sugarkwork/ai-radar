---
name: "Everroot"
genre: "other"
url: "https://github.com/aurex-ai-os/everroot"
flags: ["unverified"]
risk_notes: "ライセンスは不明。Godotの対応版はREADMEに4.7.xおよび4.8.stableで検証済みと記載されており、厳密な必要バージョンは不明。動作は独立検証していない。 GitHub APIでライセンスを確認できていません。"
repo: "aurex-ai-os/everroot"
stars: 6
forks: 0
open_issues: 0
size_kb: 27516
language: "GDScript"
created: "2026-12-18"
updated: "2026-12-18"
archived: false
license: "unknown"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134499035998474590"]
fetched_at: "2026-12-21T10:02:14.347736+00:00"
---

# Everroot

## 出来ること

- READMEによると、8方向移動、浅瀬の移動と深水での自動水泳、昼夜の照明切替、雨の描画を備えた2.5DサンドボックスRPG。等角座標変換、地面基準の描画順、コライダーの実装箇所を参照できる。

## 目的・背景

- 手描きの高解像度素材と等角投影を組み合わせた浮島のデモ。Godotで地形、照明、キャラクター移動を組み立てる際の参考になる。

## 依存関係

- Godot 4とGDScriptを使用。READMEはIsonomicon由来の素材とシェーダー移植を説明している。追加の外部依存関係は記載範囲では不明。

## 実行条件

- README記載の描画方式はGL Compatibility。基準ビューポートは640×360、既定ウィンドウは1280×720。プロジェクト全体の利用条件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Godot 4でプロジェクトを開いて実行する。WASDまたは矢印で移動し、Shiftで走る。F1でデバッグ表示、F2で等角グリッド、F3で描画順診断を切り替える。F4で太陽光を切り替える。

## 変更履歴

- 2026-12-22: 初回登録
