---
name: "Open CASCADE Technology (OCCT)"
genre: "other"
url: "https://github.com/Open-Cascade-SAS/OCCT"
repo: "Open-Cascade-SAS/OCCT"
license: "LGPL-2.1"
stars: 3353
language: "C++"
created: "2020-03-16"
updated: "2026-12-24"
forks: 814
open_issues: 435
commits_30d: 37
commit_cadence: "daily"
commits_90d: 81
size_kb: 230867
archived: false
flags: ["unverified"]
risk_notes: "READMEではLGPL-2.1に特別例外を加えた条件のほか、商用ライセンスまたは契約による利用も記載されています。適用条件の詳細は配布物内のライセンス文書を確認してください。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131818886291149030"]
fetched_at: "2026-12-27T07:45:48.238475+00:00"
---

# Open CASCADE Technology (OCCT)

## 出来ること

- 3Dサーフェス・ソリッドモデリング、CADデータ交換、可視化のための機能を提供するソフトウェア開発基盤です。主な機能はC++ライブラリとして提供されます。

## 目的・背景

- CAD、製造・計測（CAM）、数値シミュレーション（CAE）を扱うソフトウェアの開発向けとREADMEに記載されています。

## 依存関係

- READMEでは、ドキュメント生成にCMakeとDoxygen 1.8.4以降が必要とされています。DRAWを有効にした完全なビルドにはTcl/Tkが必要です。

## 実行条件

- READMEは、利用するプロジェクトとのバイナリ互換性を確保するため、通常は対象OS・コンパイラ上でOCCTを再ビルドする必要があると説明しています。対応プラットフォームの詳細はREADME記載のビルド手順を参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順では、ソースからビルドする場合は公式のBuilding OCCTガイドを参照します。生成済みドキュメントがあるパッケージでは、ガイドは`doc/overview/html/index.html`、C++ APIリファレンスは`doc/refman/html/index.html`から閲覧できます。

## 変更履歴

- 2026-12-27: 初回登録
