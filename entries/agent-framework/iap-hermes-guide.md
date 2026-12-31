---
name: "Hermes Guide"
genre: "agent-framework"
url: "https://github.com/iap/hermes-guide"
repo: "iap/hermes-guide"
license: "MIT"
stars: 52
language: "Python"
created: "2026-08-17"
updated: "2026-12-31"
forks: 3
open_issues: 2
commits_30d: 95
commit_cadence: "daily"
commits_90d: 100
size_kb: 4421
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/GitTrend0x/status/2138122932907843841"]
fetched_at: "2026-12-31T12:33:32.209303+00:00"
---

# Hermes Guide

## 出来ること

- Hermes Agent向けのコミュニティ製ガイド。プラグインは `/hermes-doctor` または `hermes guide` から設定、コンテキスト、MCP、スキル、コマンド、フック、プラグイン、メモリ、セッション、ストレージ、ダッシュボード、更新、ゲートウェイ、表示を読み取り専用で診断する。別途、各領域のトラブルシューティング用スキルを配布し、必要なものを選んで導入できる。

## 目的・背景

- Hermes本体の診断コマンドを補完し、各診断結果に理由や確認できたパス・出力を添えて問題の切り分けを支援する。READMEでは本体の診断を置き換えない独立したコミュニティプロジェクトと説明されている。

## 依存関係

- プラグインはHermes `>=0.21` が必要。スキルはプラグインとは別に、Hermesのskills tap経由で個別に導入する。

## 実行条件

- README記載の対応条件はHermes `>=0.21`。ネイティブWindowsでは `$HERMES_HOME` は `%LOCALAPPDATA%\hermes`。`hermes guide --fast` はサブプロセスを使わず各チェックを実行するが、ダッシュボードのツールチェーン検査は判定できず `unknown` と報告する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- カタログ経由では `hermes plugins install hermes-guide`、続けて `hermes plugins enable hermes-guide`。GitHubからは `hermes plugins install iap/hermes-guide --enable`。利用時はセッション内で `/hermes-doctor`、または端末で `hermes guide`。特定領域だけなら `hermes guide mcp`。スキルは `hermes skills tap add iap/hermes-guide` の後、例として `hermes skills install iap/hermes-guide/skills/diagnosing-mcp`。

## 変更履歴

- 2026-12-31: 初回登録
