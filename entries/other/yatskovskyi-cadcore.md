---
name: "cadcore"
genre: "other"
url: "https://github.com/YATSKOVSKYI/cadcore"
repo: "YATSKOVSKYI/cadcore"
license: "MIT"
stars: 79
language: "Rust"
created: "2026-05-27"
updated: "2026-12-16"
forks: 10
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 13
size_kb: 3678
archived: false
flags: ["unverified"]
risk_notes: "性能、形状の watertight 性、他CADソフトとの互換性、解析結果の一致はREADMEにある作者側の説明で、独立した実測としては確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136523734114869360"]
fetched_at: "2026-12-26T03:37:00.811143+00:00"
---

# cadcore

## 出来ること

- 純Rustで3D CADのB-Rep形状を扱うジオメトリカーネル。円形断面のポリライン掃引、フィラメントの融合と平面カット、STEP出力、B-Repの三角形メッシュ化などをREADMEで案内している。WASM向けにコンパイルできるとも説明されている。

## 目的・背景

- READMEでは、C++カーネルやFFIへの依存を避け、製造・3Dプリント・格子形状の設計やブラウザー内CADに使う軽量なRust製カーネルとして紹介している。性能や互換性に関する説明は作者側の主張。

## 依存関係

- READMEは「Zero C++ dependencies」と説明し、C++依存がないとしている。Rust依存クレートの一覧は提供されたREADME範囲では確認できない。

## 実行条件

- READMEのバッジにはRust 1.78+とある。WASM対応もREADMEに記載されているが、対応ターゲットやビルド手順の詳細は提供された範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick StartではCargo.tomlに `cadcore = "0.2.7"` を追加し、`Point3` の経路点を定義、`BRep::new()` を作成して `sweep_circle_along_polyline` で円断面を掃引し、`brep_to_step` の戻り値をファイルへ書き出す例を示している。コード例はREADME掲載の手順で、実行確認はしていない。

## 変更履歴

- 2026-12-26: 初回登録
