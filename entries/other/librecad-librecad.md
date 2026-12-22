---
name: "LibreCAD"
genre: "other"
url: "https://github.com/LibreCAD/LibreCAD"
license: "unknown"
flags: ["unverified"]
risk_notes: "DWG入出力にはDWGSUPPORTを有効にしたビルドが必要。Qtの要件はブランチごとに異なる。 GitHub APIでライセンスを確認できていません。"
repo: "LibreCAD/LibreCAD"
stars: 6743
forks: 1373
open_issues: 499
size_kb: 404298
language: "C++"
created: "2011-04-10"
updated: "2026-12-22"
archived: false
commits_30d: 80
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2134137114174619903"]
fetched_at: "2026-12-22T13:59:07.735858+00:00"
---

# LibreCAD

## 出来ること

- 2D CAD図面の作成と編集。DXF・DWGからPDF、PNG、SVGへの変換やDXF・DWG間の変換をCLIで実行できる。ESRI Shapefileは読み込み専用。DWG入出力には対応ビルドが必要。

## 目的・背景

- QCADのコミュニティ版を基にしたQt製のクロスプラットフォーム2D CAD。編集画面を開かずに図面を一括変換する用途にも対応する。

## 依存関係

- READMEのビルド要件はQt 6.4.0以上、Boost 1.55.0以上。WindowsではMinGW版Qtを指定。DXF・DWG読み込みにlibdxfrw、Shapefile読み込みにshapelibを使用する。

## 実行条件

- Qt要件は2.2.2ブランチが6.4.0以上、2.2.1が5.15.0以上、2.2が5.2.1以上。画面のない環境でPDF・PNG・SVG変換を行う際はQT_QPA_PLATFORM=offscreenを設定する。masterは最新のプレリリースコード。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式リリースから対応版を入手する。
2. DXFをPDFに変換する。
`librecad dxf2pdf -a -o drawing.pdf drawing.dxf`
3. オプションは `librecad dxf2pdf -h` で確認する。複数入力はPDFにまとめられる。Windowsで終了を待つ場合はPowerShellのStart-Processに-Wait -PassThruを指定する。

## 変更履歴

- 2026-12-22: 初回登録
