---
name: "Gatekeeper"
genre: "coding-agent"
url: "https://github.com/AgriciDaniel/gatekeeper"
repo: "AgriciDaniel/gatekeeper"
license: "MIT"
stars: 30
language: "Python"
created: "2026-09-23"
updated: "2026-09-23"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 161
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明を根拠に登録。実用上の効果や再現性は独立に確認していない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/GitTrend0x/status/2121958989474766997"]
fetched_at: "2026-12-19T06:13:19.391577+00:00"
---

# Gatekeeper

## 出来ること

- READMEでは、入力したプロンプトをルールで絞り込み、Jevの型付き判定で扱うエージェントまたはスキルを選ぶClaude Code用フックとして説明されている。結果はallow、route、suggest、confirm、escalate、blockに分類され、設定により助言やブロックを行う。別の利用方法として、Markdown手順へのルーティングも記載されている。

## 目的・背景

- READMEによると、アシスタントが担当先を推測する前にルールとJevで振り分け、判断・適用ルール・費用などを記録して閾値を調整することを目的とする。これらの機能や効果はREADMEの説明であり、独立した実測ではない。

## 依存関係

- Python 3.11以上。README記載の導入コマンドはPyYAML、jsonschema、pytestを含む開発用依存関係をインストールする。判定にはTypeSafe APIキーが必要。

## 実行条件

- README記載の手順では、リポジトリをcloneして編集可能モードでインストールし、同じPython環境でフック導入スクリプトを実行する。通常のpip install .は非対応。TypeSafe APIキーは環境変数、指定したenvファイル、または~/.config/gatekeeper/envで設定する。導入直後のshadowモードは記録のみで、コンテキスト追加やブロックを行わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：`git clone https://github.com/AgriciDaniel/gatekeeper.git && cd gatekeeper`、`pip install -e ".[test]"`、TypeSafe APIキーを設定する。`bin/gatekeeper judge marketing-team "write a welcome email sequence"`で判定を試し、`python3 scripts/install_hooks.py --global --skill --apply`でグローバルフックを導入する。最後に`bin/gatekeeper doctor`を実行する。

## 変更履歴

- 2026-12-19: 初回登録
