---
name: "pyCapCut"
genre: "other"
url: "https://github.com/GuanYixuan/pyCapCut"
repo: "GuanYixuan/pyCapCut"
stars: 821
forks: 118
open_issues: 9
size_kb: 4490
language: "Python"
created: "2025-08-04"
updated: "2026-10-16"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/SenorEmperor/status/2130584479031042240"]
fetched_at: "2026-12-29T02:52:56.631726+00:00"
---

# pyCapCut

## 出来ること

- PythonからCapCutの草稿を生成・編集するライブラリ。公式READMEには、動画・画像・音声、複数トラック、テキストと字幕、キーフレーム、エフェクト、フィルター、トランジション、テンプレート草稿の読み込みや素材・テキストの置換などが記載されている。

## 目的・背景

- CapCutで開いて編集・書き出しできる草稿を、Pythonから作成・編集するためのツール。READMEによると、生成した草稿をCapCutで開き、動画はアプリから手動で書き出す。

## 依存関係

- README記載のインストール方法は `pip install pycapcut`。個別のPython依存パッケージ一覧は、提供されたREADME本文では確認できない。

## 実行条件

- READMEではWindows、Linux、macOSでライブラリをインストールして草稿を生成・編集できると説明されている。生成した草稿を開いて動画を書き出すにはWindows版CapCutが必要で、書き出しはアプリ上で手動操作する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install pycapcut` でインストールする。2. READMEの `demo.py` 例を使う場合は、コード内の草稿フォルダパスを自分の環境に合わせる。3. `demo.py` を実行して草稿を生成する。同名の `demo` 草稿は上書きされる。4. Windows版CapCutで草稿を開き、必要に応じて編集して手動で動画を書き出す。

## 変更履歴

- 2026-12-29: 初回登録
