---
name: "AgentCAD"
genre: "mcp-server"
url: "https://github.com/jdilla1277/agentcad"
repo: "jdilla1277/agentcad"
license: "Apache-2.0"
stars: 283
language: "Python"
created: "2026-06-02"
updated: "2026-12-27"
forks: 32
open_issues: 40
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 84
size_kb: 4967
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/Jackmudr/status/2138878874935271747"]
fetched_at: "2027-01-01T11:30:59.810514+00:00"
---

# AgentCAD

## 出来ること

- AIエージェントがbuild123dのPythonスクリプトで3D CADモデルを設計するためのローカルツール。スクリプトの実行、STEP出力、PNG描画、STL/GLB/OBJメッシュ出力、幾何メトリクス、検証、モデル差分、ブラウザプレビューを扱う。CadQueryは明示的な互換モードで利用できる。READMEには形状の検査・計測、仕様チェック、部品確認、編集、視覚・寸法・構造の検証機能も記載されている。

## 目的・背景

- READMEでは、コーディングエージェントに3Dモデルを設計する能力を与えるCADツールと説明されている。

## 依存関係

- build123d Pythonスクリプトを既定で使用し、CadQueryは明示的な互換モードで利用可能。インストール例はPython 3.12の仮想環境で`pip install agentcad`を実行する手順。

## 実行条件

- READMEはローカル実行でサインアップ不要と記載。クイックスタートではPython 3.12の仮想環境を作成してインストールする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.12の仮想環境を作成し、`pip install agentcad`、`agentcad init --name phone-stand`を実行。エージェントに寸法や形状条件を伝えてモデルを設計させ、プレビューを確認する。READMEは新規作成と編集の手順としてInspect → Specify → Build → Validate → Deliverを指定している。

## 変更履歴

- 2027-01-01: 初回登録
