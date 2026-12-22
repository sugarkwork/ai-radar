---
name: "OpenRecall"
genre: "other"
url: "https://github.com/openrecall/openrecall"
repo: "openrecall/openrecall"
license: "AGPL-3.0"
stars: 2993
language: "Python"
created: "2024-05-29"
updated: "2025-09-24"
forks: 201
open_issues: 79
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4244
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135196877671092659"]
fetched_at: "2026-12-22T06:23:12.651189+00:00"
---

# OpenRecall

## 出来ること

- 公式READMEによると、画面を定期的にスクリーンショットとして保存し、画像内のテキストや画像を検索可能にして、キーワード検索や履歴のスクロールで過去の活動を見返せます。READMEはローカルAI処理、ローカル保存、Windows・macOS・Linux対応も説明しています。これらはREADME記載の機能説明であり、独立した実機検証ではありません。

## 目的・背景

- READMEでは、Windows RecallやRewind.aiの代替となる、オープンソースでプライバシーを重視したデジタル履歴ツールとして紹介されています。

## 依存関係

- README記載の前提条件はPython 3.11とGitです。

## 実行条件

- READMEにはmacOS、Windows、Linuxが前提環境として記載されています。OSごとの追加条件や、記載された全環境での動作確認状況はREADMEからは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `python3 -m pip install --upgrade --no-cache-dir git+https://github.com/openrecall/openrecall.git` でインストールし、`python3 -m openrecall.app` で起動します。保存先は `--storage-path` で指定でき、`--primary-monitor-only` を使うとプライマリーモニターのみを記録します。

## 変更履歴

- 2026-12-22: 初回登録
