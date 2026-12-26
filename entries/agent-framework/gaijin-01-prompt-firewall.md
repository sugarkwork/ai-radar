---
name: "prompt-firewall"
genre: "agent-framework"
url: "https://github.com/Gaijin-01/prompt-firewall"
repo: "Gaijin-01/prompt-firewall"
license: "MIT"
stars: 3
language: "Python"
created: "2026-11-09"
updated: "2026-11-27"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 496
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、パターン検出は不完全で、非英語の指示などを検出できない場合がある。実行経路や承認設定にも制限があり、完全な保護を主張していない。Marketplace掲載はREADME上で審査待ちとされている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123989819248328912"]
fetched_at: "2026-12-26T09:12:14.529721+00:00"
---

# prompt-firewall

## 出来ること

- Hermes Agentの3つのフックを使い、ツール出力内のインジェクションらしい箇所を隔離し、危険なツール操作を判定し、外部コンテンツを命令ではなくデータとして扱うよう通知する。READMEでは判定を正規表現とポリシー評価で行い、LLM呼び出しはしないと説明している。

## 目的・背景

- Webページ、リポジトリ内ファイル、READMEやツール結果など外部由来の内容が、エージェントへの指示や設定変更の許可として扱われるリスクを抑える目的のプラグイン。READMEはこれをセキュリティプレビューと位置づけ、完全な保護を主張していない。

## 依存関係

- READMEには、Python標準ライブラリのみを使い、外部依存関係とネットワークアクセスはないと記載されている。

## 実行条件

- Hermes Agentのプラグインとして導入・有効化する。ローカルチェックアウトからの導入、またはプラグインディレクトリへのコピー手順がREADMEにある。カタログ経由の導入は、READMEでは掲載後の手順として示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカルチェックアウトから `hermes plugins install /path/to/prompt-firewall` を実行し、続けて `hermes plugins enable prompt-firewall` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
