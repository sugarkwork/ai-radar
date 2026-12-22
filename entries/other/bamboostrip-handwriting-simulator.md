---
name: "HandWriteSim"
genre: "other"
url: "https://github.com/bamboostrip/Handwriting-simulator"
repo: "bamboostrip/Handwriting-simulator"
license: "MIT"
stars: 376
language: "Python"
created: "2026-08-07"
updated: "2026-12-21"
forks: 50
open_issues: 1
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 26
size_kb: 69067
archived: false
flags: ["unverified"]
risk_notes: "unverified：実機での動作、出力品質、実用性、再現性は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fhwofjow51260/status/2134261643614056911"]
fetched_at: "2026-12-21T21:11:17.403914+00:00"
---

# HandWriteSim

## 出来ること

- 公式READMEによると、テキスト、DOCX、Markdownを読み込み、手書きフォントと背景を選んでPNGまたはPDFへ出力できる。字間・行間・文字サイズ・筆画位置・回転にランダムな変化を加える機能や、誤字を取り消して書き直す設定も記載されている。GUIとCLIを提供。これらはREADMEに記載された機能であり、実機での出力品質や効果は未検証。

## 目的・背景

- 通常のテキストを手書き風の画像に変換するツールとしてREADMEで説明されている。

## 依存関係

- README記載の主な依存は、既定レンダリング用のNumPy・SciPy、GUI用のPySide6-Essentials、画像処理用のPillow、DOCX解析用のpython-docx、PDF出力用のimg2pdf。uvで依存関係を管理する。handrightは任意の従来型バックエンドとして記載。

## 実行条件

- READMEではPython 3.12以上（プロジェクトは3.14に固定）とuvを要求。対応OSとしてWindows x64/ARM64、macOS 13以上（Intel/Apple Silicon）、Linux x86_64 glibc 2.34以上またはaarch64 glibc 2.39以上を記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、リポジトリで `uv sync` を実行して依存関係を導入し、`uv run python main.py` または `uv run handwrite-gui` でGUIを起動する。テキストを入力してフォントと背景を選び、プレビューまたはエクスポートを実行する。CLI例は `uv run handwrite-cli "你好，世界！" --font C:/Windows/Fonts/msyh.ttc`。

## 変更履歴

- 2026-12-22: 初回登録
