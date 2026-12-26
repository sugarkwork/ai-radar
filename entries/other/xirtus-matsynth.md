---
name: "Matsynth"
genre: "other"
url: "https://github.com/xirtus/Matsynth"
repo: "xirtus/Matsynth"
license: "MPL-2.0"
stars: 212
language: "Rust"
created: "2026-12-18"
updated: "2026-12-25"
forks: 11
open_issues: 0
commits_30d: 31
commit_cadence: "daily"
commits_90d: 31
size_kb: 12697
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された見た目や性能の比較値はリポジトリ作者の報告で、独立した再現確認はしていない。READMEの入力は「Snow and ice」節の途中で終わっているため、依存関係や実行条件の全容は確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/studio_yebisu/status/2136629075511042313"]
fetched_at: "2026-12-26T05:27:02.334836+00:00"
---

# Matsynth

## 出来ること

- 数式に基づく表面形成のシミュレーションから、albedo、OpenGL normal、roughness、heightのマップを生成する。READMEでは、樹皮、岩、森林床、泥と落ち葉などの例を示し、512pxから4K以上の解像度とタイル可能性を説明している。プリセット生成のほか、参照スキャンに合わせたフィッティング、点の位置から評価するソリッド材質と土壌の機能も記載されている。

## 目的・背景

- 写真スキャンを同梱せず、表面が形成される過程をシミュレーションしてテクスチャを作ることを目的としている。READMEの比較画像・速度・サイズ・類似度は作者による報告で、独立した検証ではない。作者は遠景では自然に見える一方、近距離では樹皮の鱗片、草、岩の割れ目が合成的に見えると記している。

## 依存関係

- READMEの表示範囲では、CLIコマンド例に`cargo run --release`、Rustライブラリ利用例にGit依存の指定がある。完全な依存関係一覧は提示されたREADME本文から確認できない。

## 実行条件

- READMEのCLI例はRustのCargoで`--release`実行する。テクスチャ生成例では出力先、サイズ、seed、対象マテリアルを指定できる。全4素材を1024²で約2.8秒、4 CPU coresとする記述は作者報告で、実行環境や再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rust/Cargo環境でリポジトリを取得し、`cargo run --release -- gen --out out/ --size 2048 --seed 7 --mats bark,rock_face`を実行する。READMEでは、生成物はPoly Havenのスキャン名に合わせた`_diff`、`_nor_gl`、`_rough`、`_disp`のPNGとして出力されるとしている。

## 変更履歴

- 2026-12-26: 初回登録
