---
name: "Bluemira"
genre: "other"
url: "https://github.com/Fusion-Power-Plant-Framework/bluemira"
repo: "Fusion-Power-Plant-Framework/bluemira"
license: "LGPL-2.1"
stars: 118
language: "Python"
created: "2021-04-07"
updated: "2026-12-22"
forks: 34
open_issues: 177
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 50
size_kb: 85361
archived: false
flags: ["unverified"]
risk_notes: "放射線・移流輸送ソルバーはREADMEでWIPとされている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123680243202531459"]
fetched_at: "2026-12-25T12:00:40.536698+00:00"
---

# Bluemira

## 出来ること

- READMEによると、Bluemiraは将来の核融合炉の学際的な概念設計を支援する統合設計ツール。電力収支、燃料サイクル、外部コード連携、平衡ソルバー、形状、最適化、磁気静力学、0次元プラズマ物理、材料、ビーム有限要素構造解析などのモジュールを備える。放射線・移流輸送ソルバーはWIP。

## 目的・背景

- READMEでは、概念的な核融合炉設計で一般的な活動を行うためのフレームワークと説明されている。BLUEPRINTとMIRAの統合を起点として開発され、EU-DEMO、球状トカマク、ステラレーターの設計例が紹介されている。

## 依存関係

- READMEは一部モジュールが他のコードに依存し、外部コード向けのAPI・ファイルインターフェースを含むと説明している。全体の依存パッケージ一覧は、提示されたREADME本文から確認できない。

## 実行条件

- READMEには開発用として `python -m pip install --no-cache-dir -e .'[dev]'` と `pre-commit install -f` が記載されている。通常利用に必要なPython版、OS、依存条件は提示された本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEはインストールガイドとして `https://bluemira.readthedocs.io/en/develop/installation.html` を案内している。提示されたREADME本文内には通常利用の具体的な導入手順は含まれていない。

## 変更履歴

- 2026-12-25: 初回登録
