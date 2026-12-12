---
name: "py5"
genre: "other"
url: "https://github.com/py5coding/py5"
repo: "py5coding/py5"
license: "LGPL-2.1"
stars: 160
language: "Python"
created: "2020-09-29"
updated: "2026-10-13"
forks: 12
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 50201
archived: false
flags: []
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
risk_notes: ""
sources: ["https://x.com/0xclayo/status/2120854293003542658"]
fetched_at: "2026-12-12T09:44:16.318685+00:00"
---

# py5

## 出来ること

- PythonからProcessingの機能を使ってスケッチや静止画を作成できるライブラリ。READMEには、setup/draw関数で図形を描き、マウスクリック時に色を変える基本例がある。module、class、imported、static、processingの各モードを説明している。

## 目的・背景

- ProcessingをPythonエコシステムに統合することを目指したライブラリ。READMEでは、教育でのPython学習や、Jupyter、NumPy、Shapely、Trimesh、Matplotlib、Pillowなどとの連携を挙げている。

## 依存関係

- READMEによると、py5はJPypeを使ってJava ProcessingのJARをCPythonインタープリターから利用する。詳細な依存関係はREADMEだけでは特定できない。

## 実行条件

- READMEに記載されたインストール例では、コンピューターにJava 17がインストールされている場合、`pip install py5`でインストールする。macOS利用者向けの特別な注意事項と詳細なインストール手順は公式ドキュメントに案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Java 17をインストールした環境で`pip install py5`を実行する。READMEの基本例のように`import py5`し、`setup()`と`draw()`を定義して、最後に`py5.run_sketch()`を呼び出す。

## 変更履歴

- 2026-12-12: 初回登録
