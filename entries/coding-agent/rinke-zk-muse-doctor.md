---
name: "muse-doctor"
genre: "coding-agent"
url: "https://github.com/rinke-zk/muse-doctor"
repo: "rinke-zk/muse-doctor"
license: "MIT"
stars: 13
forks: 1
open_issues: 0
size_kb: 51
language: "Python"
created: "2026-12-15"
updated: "2026-12-16"
archived: false
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135687641433530560"]
fetched_at: "2026-12-24T05:15:52.602278+00:00"
---

# muse-doctor

## 出来ること

- エージェントのワークスペースを検査し、重要度、ファイル位置、修正案を含むレポートを出す。READMEでは、既知の形式に合う秘密情報、危険な指示、SKILL.mdの形式や重複、コンテキスト関連ファイルの欠落・空・サイズ超過、Markdown内の無効な相対リンクを検査対象としている。JSON・Markdown形式での出力や、CI向け終了コードの設定にも対応すると記載されている。

## 目的・背景

- READMEは、エージェントのワークスペースに秘密情報が記録されたり、コンテキストファイルが大きくなったりする問題を挙げ、共有前の点検を目的としている。秘密情報の検出は既知のパターンに基づくため、検出されないことは安全の保証ではないと説明している。

## 依存関係

- READMEの記載では、Python標準ライブラリのみを使用し、追加依存関係はない。

## 実行条件

- READMEのバッジにPython 3.9+とある。READMEに掲載されたコマンドは `python3 muse_doctor.py <検査対象パス>`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に従い、リポジトリをcloneしてディレクトリへ移動し、`python3 muse_doctor.py ~/my-agent-workspace` を実行する。例示用の検査対象として `examples/demo-workspace` も記載されている。

## 変更履歴

- 2026-12-24: 初回登録
