---
name: "kicad-happy"
genre: "coding-agent"
url: "https://github.com/aklofas/kicad-happy"
repo: "aklofas/kicad-happy"
license: "MIT"
stars: 2146
language: "Python"
created: "2026-03-09"
updated: "2026-12-22"
forks: 193
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 9031
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2133985143836528779"]
fetched_at: "2026-12-24T06:26:40.570960+00:00"
---

# kicad-happy

## 出来ること

- KiCadの回路図、PCBレイアウト、Gerberを構造化して解析し、部品値とデータシートの照合、設計ルール確認、電源レール計算、アナログ回路のngspiceシミュレーションなどを行うとREADMEに記載されています。Claude Code、OpenAI Codex、GitHub Copilot CLI、Google Antigravity、opencode、GitHub Action、単体Pythonスクリプトでの利用方法が示されています。

## 目的・背景

- 基板発注前に設計上の問題を見つけるためのAI支援設計レビュー。READMEには、フィードバック抵抗からの電圧計算、結晶負荷容量の確認、ネット接続の異常検出、EMC確認項目の作成などの例があります。例示された検出結果や効果はREADMEの説明であり、ここでは独立に再現確認していません。

## 依存関係

- READMEによると、解析スクリプトはPython 3.10以降で、必須の依存パッケージはありません。SPICEシミュレーションにはngspiceを使用すると記載されています。

## 実行条件

- READMEでは、Python 3.10以降を解析スクリプトの実行条件とし、DockerやKiCadのインストールは不要と説明しています。利用するエージェントやGitHub Actionには個別の導入方法が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用するエージェントに応じてREADME記載の導入方法を選び、KiCadプロジェクトを指定してレビューを依頼します。OpenAI Codexでは、組み込みのskill-installerを使い `https://github.com/aklofas/kicad-happy` からスキルを導入する手順が示されています。

## 変更履歴

- 2026-12-24: 初回登録
