---
name: "Token Tracker (tt)"
genre: "coding-agent"
url: "https://github.com/stormzhang/token-tracker"
repo: "stormzhang/token-tracker"
license: "MIT"
stars: 553
language: "Python"
created: "2026-05-08"
updated: "2026-10-10"
forks: 61
open_issues: 15
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 6
size_kb: 5082
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果は作者の説明であり、独立した動作確認はしていない。README末尾は入力内で途中までのため、記載範囲を超える条件は確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/bkdgiffug/status/2133171029316960604"]
fetched_at: "2026-12-25T22:23:44.865110+00:00"
---

# Token Tracker (tt)

## 出来ること

- Claude Code、Codex、Kimi Codeのローカル利用データを読み取り、token用量、等価コスト、5時間・7日枠の状態を表示するCLIツール。カスタム状態表示、日・週・月のレポート、セッション一覧、複数エージェントのセッションをまとめるサイドバーを備えるとREADMEに記載。

## 目的・背景

- 複数のAIエージェントのtoken使用量やコストを、ローカルのセッションデータから継続的に確認・集計する目的のツール。データはローカル保存で、収集・アップロードしないとREADMEは説明している。

## 依存関係

- READMEにはPython 3.11以上の表示がある。インストールスクリプトはuv、pipx、または専用venvを選ぶと説明されている。個別の依存パッケージ一覧は入力されたREADME範囲では確認できない。

## 実行条件

- READMEはmacOS、Linux、Windows対応を記載し、Windowsのコンソール文字コード等への対応にも触れている。Claude Code、Codex、Kimi Codeの状態表示や連携機能は各エージェントの導入状況・公式インターフェース等に依存する。実行環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは `curl -sSL https://raw.githubusercontent.com/stormzhang/token-tracker/main/install.sh | bash`。導入後に `tt setup` で状態表示などを設定し、`tt status`、`tt weekly`、`tt monthly`、`tt sessions` などを実行する。セットアップやコマンドはREADMEの記載であり、実行確認はしていない。

## 変更履歴

- 2026-12-25: 初回登録
