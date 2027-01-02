---
name: "AutoCAD Automation Scripts for Electrical Engineers"
genre: "other"
url: "https://github.com/harrissohail6/AutoCAD-Automation-Scripts"
repo: "harrissohail6/AutoCAD-Automation-Scripts"
license: "MIT"
stars: 11
language: "Python"
created: "2025-12-05"
updated: "2025-12-05"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 45
archived: false
flags: ["unverified"]
risk_notes: "READMEにある作業時間短縮やBOMの正確性は作者の記述で、独立検証されていない。AutoCAD固有機能との互換性はREADMEから確認できず、記載された対象はDXFファイル操作。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2139166534891110590"]
fetched_at: "2027-01-02T14:30:39.146385+00:00"
---

# AutoCAD Automation Scripts for Electrical Engineers

## 出来ること

- DXF図面への電気シンボルの座標指定による一括挿入、複数図面のレイヤー標準化、図面内ブロック属性からの部材表（BOM）抽出とExcel出力、接続データからのケーブルスケジュール生成、表題欄の一括更新、標準電気シンボルライブラリの生成をREADMEで案内している。

## 目的・背景

- 電気設計CADで繰り返す作業を自動化し、手作業を減らすことを目的とする。作業時間の削減量はREADMEに記載された作者の主張であり、独立した測定結果ではない。

## 依存関係

- README記載: Python 3.8以上、ezdxf 1.0.0以上、openpyxl 3.0.0以上、pandas 1.3.0以上、click 8.0.0以上。

## 実行条件

- Python 3.8以上とpipが必要。READMEは仮想環境の作成、requirements.txtからの依存導入、PythonモジュールとしてのCLI実行例を示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してディレクトリへ移動し、仮想環境を作成・有効化して `pip install -r requirements.txt` を実行する。例: `python -m scripts.block_inserter input.dxf positions.csv -o output.dxf`。

## 変更履歴

- 2027-01-02: 初回登録
